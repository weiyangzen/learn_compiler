# Research: sources/linux/drivers/rtc/rtc-nvidia-vrs10.c

## Purpose
This driver supports the RTC inside NVIDIA VRS-10 voltage-regulator specification devices over I2C with PEC enabled. It exposes a 32-bit seconds counter, alarm programming, wake control, and interrupt reporting.

## Important APIs/Data Structures
- `struct nvvrs_rtc_info` stores device, I2C client, RTC device, and IRQ.
- Register constants define vendor/model, interrupt sources, control bits, RTC time bytes, and alarm bytes.
- `nvvrs_update_bits()` implements read-modify-write over SMBus byte operations.
- `nvvrs_rtc_ops` provides time, alarm, and a no-op alarm IRQ enable method.

## Control Flow
Probe requires an IRQ, enables I2C PEC, reads vendor/model revision, clears pending interrupt sources, allocates the RTC, requests a threaded IRQ, initializes wakeup, and registers. Time reads and writes access four RTC bytes MSB-first or MSB-to-LSB because PEC mode does not support multi-byte transfers. Alarm enable sets RTC wake and power-up bits; disable clears them and writes `0xffffffff` to alarm bytes. The IRQ handler checks `INT_SRC1` for the RTC bit, reports `RTC_AF`, then clears all interrupt-source registers by writeback.

## Dependencies
The driver depends on I2C SMBus byte access with PEC, RTC core APIs, threaded interrupts, PM sleep hooks, and OF compatible `nvidia,vrs-10`.

## Integration Points
The RTC range is 2000-2099. Device wakeup is initialized through `devm_device_init_wakeup()`. Suspend sets `RTC_WAKE` and enables IRQ wake; resume clears `FORCE_ACT` and disables IRQ wake.

## Risks
`nvvrs_rtc_set_alarm()` disables the alarm when `enabled` is false but then immediately calls `nvvrs_rtc_enable_alarm()` and writes the alarm time regardless, so disabled alarm semantics need careful review. `alarm_irq_enable()` is intentionally a no-op because IRQ enable is not independent. Four-byte time writes are not atomic. Model revisions below `0x40` are rejected.

## Test/Build Signals
Build with I2C, RTC, IRQ, and PM sleep support. Runtime tests should verify PEC communication, revision gating, 32-bit time read/write, disabled alarm behavior, IRQ clearing of all sources, and suspend/resume wake behavior.
