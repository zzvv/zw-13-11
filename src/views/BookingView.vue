<template>
  <div class="booking-view">
    <div class="booking-inner">
      <h1 class="page-title">填写订单</h1>

      <el-steps :active="step" finish-status="success" class="booking-steps">
        <el-step title="确认信息" />
        <el-step title="填写乘机人" />
        <el-step title="支付确认" />
      </el-steps>

      <!-- Step 1: Confirm Info -->
      <div v-if="step === 0" class="step-content">
        <div class="info-card">
          <h3>{{ isFlight ? '航班信息' : '酒店信息' }}</h3>
          <div v-if="isFlight && item" class="flight-summary">
            <div class="airline">{{ item.airline.name }} {{ item.flightNo }}</div>
            <div class="time-row">
              <span class="time">{{ item.departTime }}</span>
              <el-icon class="arrow"><Right /></el-icon>
              <span class="time">{{ item.arriveTime }}</span>
            </div>
            <div class="airport-row">
              <span>{{ item.from.airport }}</span>
              <span>{{ item.to.airport }}</span>
            </div>
            <div class="meta">{{ item.date }} · {{ item.duration }} · {{ item.stops === 0 ? '直飞' : item.stops + '次经停' }}</div>
          </div>
          <div v-else-if="item" class="hotel-summary">
            <div class="hotel-name">{{ item.name }}</div>
            <div class="hotel-meta">{{ item.star }}星 · {{ item.address }}</div>
          </div>
        </div>

        <div class="info-card">
          <h3>价格明细</h3>
          <div class="price-detail">
            <template v-if="isFlight">
              <div class="row" v-if="searchParams.adults > 0">
                <span>机票（成人 {{ searchParams.adults }}人）</span>
                <span>¥{{ adultPrice }}</span>
              </div>
              <div class="row" v-if="searchParams.children > 0">
                <span>机票（儿童 {{ searchParams.children }}人）</span>
                <span>¥{{ childPrice }}</span>
              </div>
              <div class="row" v-if="searchParams.infants > 0">
                <span>机票（婴儿 {{ searchParams.infants }}人）</span>
                <span>¥{{ infantPrice }}</span>
              </div>
            </template>
            <template v-else>
              <div class="row">
                <span>房费（{{ searchParams.rooms }}间）</span>
                <span>¥{{ route.query.price }}</span>
              </div>
            </template>
            <div class="row">
              <span>税费</span>
              <span>¥{{ taxPrice }}</span>
            </div>
            <div class="row total">
              <span>应付总额</span>
              <span class="amount">¥{{ totalPrice }}</span>
            </div>
          </div>
        </div>

        <div class="info-card" v-if="isFlight">
          <h3>乘机人数量</h3>
          <div class="passenger-count">
            <span v-if="searchParams.adults > 0" class="count-tag">成人 {{ searchParams.adults }}</span>
            <span v-if="searchParams.children > 0" class="count-tag child">儿童 {{ searchParams.children }}</span>
            <span v-if="searchParams.infants > 0" class="count-tag infant">婴儿 {{ searchParams.infants }}</span>
            <span class="count-total">共 {{ totalPassengers }} 人</span>
          </div>
        </div>

        <div class="info-card">
          <h3>预订平台</h3>
          <div class="platform-tag">{{ route.query.platform }}</div>
        </div>

        <div class="step-actions">
          <el-button type="primary" size="large" @click="step = 1">下一步</el-button>
        </div>
      </div>

      <!-- Step 2: Passenger Info -->
      <div v-else-if="step === 1" class="step-content">
        <div v-if="isFlight">
          <div class="info-card contact-card">
            <h3>联系人信息</h3>
            <el-form :model="contactForm" label-width="100px">
              <el-form-item label="手机号">
                <el-input v-model="contactForm.phone" placeholder="请输入联系人手机号" />
              </el-form-item>
              <el-form-item label="邮箱">
                <el-input v-model="contactForm.email" placeholder="请输入邮箱（选填）" />
              </el-form-item>
            </el-form>
          </div>

          <div
            v-for="(passenger, index) in passengers"
            :key="index"
            class="info-card passenger-card"
            :class="[passenger.type]"
          >
            <div class="passenger-header">
              <h3>乘机人 {{ index + 1 }}</h3>
              <el-tag v-if="passenger.type === 'adult'" type="info" size="small">成人 · 12岁及以上</el-tag>
              <el-tag v-else-if="passenger.type === 'child'" type="warning" size="small">儿童 · 2-11岁</el-tag>
              <el-tag v-else-if="passenger.type === 'infant'" type="danger" size="small">婴儿 · 2岁以下</el-tag>
            </div>
            <el-form :model="passenger" label-width="100px">
              <el-form-item label="姓名">
                <el-input v-model="passenger.name" placeholder="请输入姓名" />
              </el-form-item>
              <el-form-item label="证件类型">
                <el-select v-model="passenger.idType" style="width: 100%">
                  <el-option label="身份证" value="idcard" />
                  <el-option label="护照" value="passport" />
                </el-select>
              </el-form-item>
              <el-form-item label="证件号码">
                <el-input v-model="passenger.idNumber" placeholder="请输入证件号码" />
              </el-form-item>
              <el-form-item v-if="passenger.type === 'infant'" label="出生日期">
                <el-date-picker
                  v-model="passenger.birthDate"
                  type="date"
                  placeholder="请选择出生日期"
                  style="width: 100%"
                  value-format="YYYY-MM-DD"
                />
              </el-form-item>
            </el-form>
          </div>
        </div>

        <div v-else class="info-card">
          <h3>入住人信息</h3>
          <el-form :model="hotelGuestForm" label-width="100px">
            <el-form-item label="姓名">
              <el-input v-model="hotelGuestForm.name" placeholder="请输入入住人姓名" />
            </el-form-item>
            <el-form-item label="手机号">
              <el-input v-model="hotelGuestForm.phone" placeholder="请输入手机号" />
            </el-form-item>
          </el-form>
        </div>

        <div class="step-actions">
          <el-button @click="step = 0">上一步</el-button>
          <el-button type="primary" size="large" @click="goToPayment">下一步</el-button>
        </div>
      </div>

      <!-- Step 3: Payment -->
      <div v-else-if="step === 2" class="step-content">
        <div class="info-card pay-card">
          <h3>支付订单</h3>
          <div class="pay-amount">
            <span class="label">应付金额</span>
            <span class="amount">¥{{ totalPrice }}</span>
          </div>
          <div class="pay-platform">通过 {{ route.query.platform }} 预订</div>
          <el-divider />
          <el-radio-group v-model="payMethod">
            <el-radio label="alipay">支付宝</el-radio>
            <el-radio label="wechat">微信支付</el-radio>
            <el-radio label="card">银行卡</el-radio>
          </el-radio-group>
        </div>

        <div class="step-actions">
          <el-button @click="step = 1">上一步</el-button>
          <el-button type="primary" size="large" @click="submitOrder">确认支付</el-button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useOrdersStore } from '../stores/orders'
import { useSearchStore } from '../stores/search'
import { generateFlights } from '../data/mockFlights'
import { generateHotels } from '../data/mockHotels'

const route = useRoute()
const router = useRouter()
const ordersStore = useOrdersStore()
const searchStore = useSearchStore()

const step = ref(0)
const payMethod = ref('alipay')

const isFlight = computed(() => route.params.type === 'flight')
const searchParams = computed(() => searchStore.searchParams)

const basePrice = computed(() => Number(route.query.price) || 0)
const totalPassengers = computed(() => {
  if (!isFlight.value) return 1
  return searchParams.value.adults + searchParams.value.children + searchParams.value.infants
})

const adultPrice = computed(() => basePrice.value * searchParams.value.adults)
const childPrice = computed(() => Math.round(basePrice.value * 0.75) * searchParams.value.children)
const infantPrice = computed(() => Math.round(basePrice.value * 0.1) * searchParams.value.infants)

const flightSubtotal = computed(() => adultPrice.value + childPrice.value + infantPrice.value)
const subtotalPrice = computed(() => isFlight.value ? flightSubtotal.value : basePrice.value)
const taxPrice = computed(() => Math.round(subtotalPrice.value * 0.1))
const totalPrice = computed(() => subtotalPrice.value + taxPrice.value)

const item = computed(() => {
  if (isFlight.value) {
    const all = generateFlights('北京', '上海', '2024-07-01')
    return all.find(f => f.id === route.params.id)
  } else {
    const all = generateHotels('上海')
    return all.find(h => h.id === route.params.id)
  }
})

const contactForm = ref({
  phone: '',
  email: ''
})

const hotelGuestForm = ref({
  name: '',
  phone: ''
})

const passengers = ref([])

function initPassengers() {
  const list = []
  for (let i = 0; i < searchParams.value.adults; i++) {
    list.push({
      type: 'adult',
      name: '',
      idType: 'idcard',
      idNumber: '',
      birthDate: ''
    })
  }
  for (let i = 0; i < searchParams.value.children; i++) {
    list.push({
      type: 'child',
      name: '',
      idType: 'idcard',
      idNumber: '',
      birthDate: ''
    })
  }
  for (let i = 0; i < searchParams.value.infants; i++) {
    list.push({
      type: 'infant',
      name: '',
      idType: 'idcard',
      idNumber: '',
      birthDate: ''
    })
  }
  passengers.value = list
}

onMounted(() => {
  if (isFlight.value) {
    initPassengers()
  }
})

function goToPayment() {
  if (isFlight.value) {
    if (!contactForm.value.phone) {
      ElMessage.warning('请填写联系人手机号')
      return
    }
    for (let i = 0; i < passengers.value.length; i++) {
      const p = passengers.value[i]
      if (!p.name) {
        ElMessage.warning(`请填写乘机人 ${i + 1} 的姓名`)
        return
      }
      if (!p.idNumber) {
        ElMessage.warning(`请填写乘机人 ${i + 1} 的证件号码`)
        return
      }
      if (p.type === 'infant' && !p.birthDate) {
        ElMessage.warning(`请填写乘机人 ${i + 1} 的出生日期`)
        return
      }
    }
  } else {
    if (!hotelGuestForm.value.name || !hotelGuestForm.value.phone) {
      ElMessage.warning('请填写入住人信息')
      return
    }
  }
  step.value = 2
}

function submitOrder() {
  const order = {
    type: route.params.type,
    itemId: route.params.id,
    itemName: item.value ? (isFlight.value ? item.value.airline.name + ' ' + item.value.flightNo : item.value.name) : '',
    platform: route.query.platform,
    price: totalPrice.value,
    passengerCount: totalPassengers.value
  }

  if (isFlight.value) {
    order.contact = { ...contactForm.value }
    order.passengers = passengers.value.map(p => ({ ...p }))
  } else {
    order.passenger = { ...hotelGuestForm.value }
  }

  const newOrder = ordersStore.addOrder(order)
  ElMessage.success('订单提交成功')
  router.push('/orders')
}
</script>

<style scoped lang="scss">
.booking-view {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}
.page-title { font-size: 24px; font-weight: 700; margin-bottom: 20px; }
.booking-steps { margin-bottom: 30px; }
.info-card {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  margin-bottom: 16px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  h3 { font-size: 16px; font-weight: 700; margin-bottom: 16px; }
}
.passenger-card {
  border-left: 4px solid #dcdfe6;
  &.adult { border-left-color: #409eff; }
  &.child { border-left-color: #e6a23c; }
  &.infant { border-left-color: #f56c6c; }
  .passenger-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
    h3 { margin-bottom: 0; }
  }
}
.contact-card {
  border-left: 4px solid #67c23a;
}
.passenger-count {
  display: flex;
  gap: 8px;
  align-items: center;
  flex-wrap: wrap;
  .count-tag {
    display: inline-block;
    padding: 4px 12px;
    background: #ecf5ff;
    color: #409eff;
    border-radius: 6px;
    font-size: 13px;
    font-weight: 600;
    &.child {
      background: #fdf6ec;
      color: #e6a23c;
    }
    &.infant {
      background: #fef0f0;
      color: #f56c6c;
    }
  }
  .count-total {
    margin-left: auto;
    font-size: 14px;
    font-weight: 600;
    color: #303133;
  }
}
.flight-summary {
  .airline { font-size: 16px; font-weight: 600; margin-bottom: 8px; }
  .time-row {
    display: flex;
    align-items: center;
    gap: 12px;
    .time { font-size: 24px; font-weight: 700; }
    .arrow { color: #c0c4cc; }
  }
  .airport-row {
    display: flex;
    justify-content: space-between;
    max-width: 280px;
    font-size: 13px;
    color: #909399;
    margin-top: 4px;
  }
  .meta { font-size: 13px; color: #909399; margin-top: 8px; }
}
.hotel-summary {
  .hotel-name { font-size: 18px; font-weight: 700; }
  .hotel-meta { font-size: 13px; color: #909399; margin-top: 4px; }
}
.price-detail {
  .row {
    display: flex;
    justify-content: space-between;
    padding: 8px 0;
    font-size: 14px;
    color: #606266;
    &.total {
      border-top: 1px dashed #e4e7ed;
      margin-top: 8px;
      padding-top: 12px;
      font-size: 16px;
      font-weight: 700;
      .amount { color: #f56c6c; font-size: 22px; }
    }
  }
}
.platform-tag {
  display: inline-block;
  padding: 4px 12px;
  background: #f0f5ff;
  color: #0066FF;
  border-radius: 6px;
  font-size: 13px;
  font-weight: 600;
}
.pay-card {
  text-align: center;
  .pay-amount {
    margin: 20px 0;
    .label { display: block; font-size: 13px; color: #909399; margin-bottom: 8px; }
    .amount { font-size: 40px; font-weight: 700; color: #f56c6c; }
  }
  .pay-platform { font-size: 13px; color: #606266; margin-bottom: 16px; }
}
.step-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
}
</style>
