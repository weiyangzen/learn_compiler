# Research: sources/linux/drivers/rtc/rtc-cmos.c

## Purpose
`rtc-cmos.c` is the RTC class driver for PC-style MC146818/CMOS RTC hardware used by PCs, ACPI systems, and compatible platforms. It bridges legacy CMOS register access, RTC alarms, NVRAM, ACPI fixed RTC events, optional HPET RTC emulation, and suspend/poweroff wake behavior.

## Important APIs/Data Structures
`struct cmos_rtc` is the single global device state: RTC device, IRQ, I/O resource, alarm expiry, ACPI/platform wake hooks, extended alarm register offsets, century register offset, and suspend alarm snapshot. The driver uses `CMOS_READ()`/`CMOS_WRITE()` under global `rtc_lock`, `mc146818_get_time()`, `mc146818_set_time()`, and `mc146818_avoid_UIP()`. `cmos_rtc_ops` exposes time, alarm, procfs, and alarm IRQ callbacks, while NVRAM is exported through `devm_rtc_nvmem_register()`.

## Control Flow
Initialization probes a platform device, claims I/O or memory resources, derives NVRAM size and alarm/century register metadata from platform data or ACPI FADT, allocates the RTC, validates MC146818 accessibility, initializes frequency/control state, requests an IRQ or HPET emulated handler, registers the RTC and NVRAM, and installs the ACPI fixed-event handler when applicable. Alarm reads/writes avoid update-in-progress windows, encode wildcard fields, and validate supported alarm horizon. Interrupt handling reads and masks RTC status, enforces oneshot alarm behavior, and reports RTC events. Suspend masks non-wake IRQs, enables wake for AIE, saves alarm state, and resume restores alarm/control state after BIOS interference.

## Dependencies
The file depends on MC146818 RTC accessors, platform resources, RTC core, spinlocks, PM, ACPI FADT/fixed events when enabled, HPET RTC emulation on x86 when configured, OF setup for some platforms, and nvmem registration.

## Integration Points
It registers platform driver `rtc_cmos` and alias `platform:rtc_cmos`; ACPI matching uses `ACPI_CMOS_RTC_IDS`. x86 boot/timekeeping code and legacy NVRAM users share the same CMOS registers, so `rtc_lock` is part of the cross-subsystem contract.

## Risks
This driver has global singleton state and must coexist with firmware, HPET emulation, ACPI SCI alarm delivery, and legacy direct CMOS users. Every CMOS access must hold `rtc_lock` with interrupts disabled. Alarm range varies from one day to one year depending on FADT/platform registers. Firmware can modify alarm state during suspend, so the restore path is critical. Poweroff alarm handling includes workarounds for buggy BIOS auto-reboot behavior.

## Test/Build Signals
Build coverage should include combinations with and without ACPI, HPET emulation, OF, procfs, and RTC dev interfaces. Runtime signals include correct `/dev/rtc` time reads, NVRAM exposure, alarm wake from S3/S4/S5 where supported, no HPET/RTC IRQ conflicts, sane proc output, and no resource conflicts claiming CMOS I/O ports.
