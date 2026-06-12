# Research: sources/linux/drivers/rtc/rtc-ds1511.c

## Purpose
This file implements a platform RTC driver for the Dallas DS1511 memory-mapped RTC. It exposes calendar time, a date/time alarm when an IRQ line is available, and the chip's small battery-backed RAM through the RTC nvmem helper. Probe also enables the oscillator/countdown path and clears the DS1511 watchdog counters, although it does not register a watchdog device.

## Important APIs and Data Structures
- `struct ds1511_data` stores the `rtc_device`, mapped I/O address, optional IRQ, and an alarm lock.
- `ds1511_rtc_ops` provides `.read_time`, `.set_time`, `.read_alarm`, `.set_alarm`, and `.alarm_irq_enable`.
- `rtc_write()` and `rtc_read()` are global register helpers using `ds1511_base` plus optional `reg_spacing`.
- `ds1511_nvram_read()` and `ds1511_nvram_write()` back an nvmem provider named `ds1511_nvram` with `DS1511_RAM_MAX` bytes.

## Control Flow
Probe allocates state, maps resource 0, fetches IRQ 0, initializes control registers, clears watchdog registers, enables updates, warns on low voltage, allocates/registers the RTC, optionally requests the shared IRQ, and registers nvmem. Time set/read sequences stop RTC updates with `rtc_disable_update()`, perform BCD register transfers, and resume updates. Alarm programming writes day/hour/min/sec alarm registers, toggles `DS1511_TIE`, and clears interrupt state by reading control A. The interrupt handler checks `DS1511_IRQF`, reports `RTC_IRQF | RTC_AF`, and returns `IRQ_NONE` when no RTC flag was set.

## Dependencies
The driver depends on platform resources, memory-mapped byte I/O, Linux RTC core, interrupts, BCD helpers, and nvmem integration through `devm_rtc_nvmem_register()`. It has no OF match table and binds by platform driver name or module alias `platform:ds1511`.

## Integration Points
Board code must provide the memory resource and optionally an IRQ. User space sees `/dev/rtc*`, alarm operations only if an IRQ exists, and nvmem cells/character access through the RTC nvmem registration. `range_max` is capped at 2099 and `alarm_offset_max` is 28 days minus one second.

## Risks
Global `ds1511_base` and the global `ds1511_lock` make the driver effectively single-instance despite per-device state. NVRAM accesses are not protected by the same spinlock used for time updates. `platform_get_irq()` errors less than zero are stored directly, and only exactly zero clears alarm support, so negative IRQ results can leave alarm ops present but returning behavior depends on later checks. Alarm matching is limited to month day/hour/min/sec and cannot represent full dates.

## Test/Build Signals
Build coverage requires `CONFIG_RTC_DRV_DS1511` and a platform device named `ds1511`. Useful runtime signals are successful `devm_platform_ioremap_resource()`, no low-voltage warning from control A, registered RTC device, optional IRQ request success, alarm delivery via `rtc_update_irq()`, and visible `ds1511_nvram` nvmem data.
