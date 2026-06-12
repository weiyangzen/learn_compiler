# Research: sources/linux/drivers/rtc/rtc-pxa.c

## Purpose
This platform driver supports PXA27x/PXA3xx RTC hardware. It provides PXA calendar/alarm operations while also initializing SA1100-compatible RTC sub-device state for shared legacy functionality.

## Important APIs/data structures
`struct pxa_rtc` embeds `struct sa1100_rtc`, stores MMIO resource/base, RTC device, and a spinlock. `pxa_rtc_ops` provides read/set time, read/set alarm, alarm IRQ enable, and proc reporting. Helper functions encode/decode split year/date (`RYCR`/`RYAR1`) and day/time (`RDCR`/`RDAR1`) registers.

## Control flow
Probe allocates private data, gets MMIO and two IRQs, allocates the embedded SA1100 RTC device, maps registers, requests IRQs through `pxa_rtc_open()`, initializes SA1100 compatibility pointers, calls `sa1100_rtc_init()`, disables PXA interrupt enables, registers a PXA RTC device, and enables wakeup. IRQ handling clears sources, temporarily disables RTC interrupts, maps alarm/update/periodic flags to RTC events, calls `rtc_update_irq()`, and restores interrupt bits. Time and alarm reads/writes directly encode or decode PXA calendar registers under locking for alarm paths.

## Dependencies
The driver depends on platform devices, MMIO, RTC core, interrupts, OF matching, PM sleep hooks, spinlocks, proc callbacks, and local header `rtc-sa1100.h`.

## Integration points
OF compatible is `marvell,pxa-rtc`; platform alias is `pxa-rtc`. The SA1100 helper integration uses the same mapped registers for legacy counter, status, alarm, and trim. Suspend/resume enable IRQ wake on the alarm IRQ when wakeup is allowed.

## Risks
Probe calls `pxa_rtc_open()` and ignores its return value, so IRQ request failures may be hidden until later behavior breaks. The IRQ handler calls `rtc_update_irq()` even if no event bits were detected. Register status writes must preserve trigger-clearing semantics and avoid accidentally clearing enable bits. PXA and SA1100 registration coexist, so changes must avoid conflicting ownership of shared registers.

## Test/build signals
Build coverage needs platform, OF, RTC, PM sleep, and SA1100 RTC helper availability. Runtime signals include both IRQs being requested, SA1100 init success, PXA RTC registration, proc output for trim/update/periodic state, alarm/update/periodic IRQ event reporting, and wake IRQ enable/disable during suspend/resume.
