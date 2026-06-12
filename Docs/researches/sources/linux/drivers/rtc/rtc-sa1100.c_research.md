# Research: sources/linux/drivers/rtc/rtc-sa1100.c

## Purpose
This file implements the RTC class driver for StrongARM SA11x0, PXA2xx, and related Marvell MMP RTC blocks. It exposes a seconds counter, one-shot alarm, 1 Hz update interrupt, and proc diagnostics through the Linux RTC subsystem.

## Important APIs and Data Structures
The driver uses `struct sa1100_rtc` from `rtc-sa1100.h` to hold MMIO register pointers, IRQ numbers, the RTC device, clock, and spinlock. Its `rtc_class_ops` provide `read_time`, `set_time`, `read_alarm`, `set_alarm`, `proc`, and `alarm_irq_enable`. `sa1100_rtc_init()` is exported so platform-specific glue can reuse the common setup.

## Control Flow
Probe obtains named IRQs, allocates the private state and RTC device, maps registers, selects register offsets based on SA1100 versus MMP layout, enables wakeup, and calls `sa1100_rtc_init()`. Initialization enables the clock, programs a default divider if `RTTR` is zero, registers the RTC device, and clears stale alarm/update flags. Reads and writes convert directly between `rtc_time` and the raw seconds counter. Alarm setup clears pending status, writes `RTAR`, and toggles `RTSR_ALE`. The shared IRQ handler clears status, preserves enabled bits, reports `RTC_AF` and `RTC_UF`, and contains explicit mitigation for spurious SA11xx `RTSR_HZ` state.

## Dependencies
The code depends on platform IRQ resources named `rtc 1Hz` and `rtc alarm`, a clock provider, MMIO resources, optional OF compatibles `mrvl,sa1100-rtc` and `mrvl,mmp-rtc`, and RTC core helpers.

## Integration Points
It registers as platform driver `sa1100-rtc` and exports wakeup support through the alarm IRQ. Proc output surfaces trim/divider and RTSR register state for diagnostics. The exported `sa1100_rtc_init()` is the main integration seam with alternate SA1100-family platform code.

## Risks
The driver is sensitive to SoC-specific register layout selection. Clock divider initialization resets the counter to zero when `RTTR` is uninitialized. Interrupt handling relies on write-one/clear semantics and workarounds for spurious flags, so status-bit changes need hardware validation. The RTC range is limited to 32-bit seconds.

## Test and Build Signals
Useful build signals are successful compilation with `CONFIG_RTC_DRV_SA1100`, OF matching, and no unresolved export use of `sa1100_rtc_init`. Runtime signals include correct 1 Hz/proc status, alarm IRQ delivery, wake from suspend via alarm, and time range behavior near `U32_MAX`.
