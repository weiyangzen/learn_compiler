# Research: sources/linux/drivers/rtc/rtc-nct6694.c

## Purpose
This driver exposes the Nuvoton NCT6694 RTC over the parent device's USB/MFD command interface. It provides BCD time, hour/minute/second alarm, and alarm IRQ handling.

## Important APIs/Data Structures
- Packed message structs `nct6694_rtc_time`, `nct6694_rtc_alarm`, and `nct6694_rtc_status` define USB command payloads.
- `union nct6694_rtc_msg` provides shared storage for command responses/requests.
- `struct nct6694_rtc_data` stores parent `nct6694`, RTC device, message buffer, and mapped IRQ.
- `nct6694_rtc_ops` exposes time, alarm, and alarm IRQ enable operations.

## Control Flow
Probe allocates state and the shared message buffer, creates an IRQ mapping from the parent irqdomain, registers cleanup for the mapping, initializes wakeup, allocates the RTC, stores parent data, sets range 2000-2099, stores driver data, requests a threaded IRQ, and registers. Time and alarm operations build static command headers, use `nct6694_read_msg()` or `nct6694_write_msg()`, and translate BCD fields. IRQ handling writes status with IRQ-enable bits and write-one-clear pending status, then reports `RTC_IRQF | RTC_AF` under `rtc_lock()`.

## Dependencies
The driver depends on the NCT6694 MFD core, its command header and message APIs, parent irqdomain, platform device plumbing, and RTC APIs.

## Integration Points
The platform alias is `nct6694-rtc`. The alarm IRQ is mapped from `NCT6694_IRQ_RTC` in the parent domain. Wakeup is initialized with `devm_device_init_wakeup()`.

## Risks
The shared `data->msg` union is reused by all operations; concurrent RTC operations depend on RTC core serialization and explicit `rtc_lock()` in the IRQ path. Alarm date fields are not supported. `nct6694_rtc_alarm_irq_enable()` updates `sts->irq_en` based on whatever was last in the union rather than first reading current device status, so stale local state could matter.

## Test/Build Signals
Build with the NCT6694 MFD, irqdomain, platform, and RTC support. Runtime tests should cover parent domain mapping, time read/write BCD conversion, alarm enable/disable, IRQ write-one-clear behavior, and concurrent alarm IRQ with userspace RTC operations.
