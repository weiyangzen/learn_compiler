# Research: sources/linux/drivers/rtc/rtc-m48t59.c

## Purpose
This file implements an RTC driver for ST M48T59, M48T02, and M48T08 Timekeeper/NVRAM chips. It supports timekeeping, alarm IRQs when the variant and platform IRQ allow it, battery status reporting, and NVMEM access to battery-backed RAM.

## Important APIs and Data Structures
`struct m48t59_private` stores the mapped I/O address, IRQ, RTC device, and spinlock shared by RTC and NVRAM access. The driver uses `struct m48t59_plat_data` from `<linux/rtc/m48t59.h>` for type, offset, and custom byte accessors. `m48t59_rtc_ops` exposes time, alarm, proc, and alarm IRQ enable methods. `m48t59_nvram_read()` and `m48t59_nvram_write()` implement the NVMEM provider callbacks.

## Control Flow
Probe accepts either memory or I/O resources. Memory-mapped devices can use default `readb`/`writeb` helpers; I/O-mapped devices require platform-provided accessors. The chip type chooses the RTC register offset and whether alarm support is cleared. Time reads/writes set READ or WRITE control bits under lock and convert BCD calendar fields. Alarm support requires a valid IRQ and programs the alarm date/hour/min/sec registers. IRQ handling checks the alarm flag and reports an RTC alarm event. Probe registers NVMEM before registering the RTC.

## Dependencies
The driver depends on platform resources, platform data for non-MMIO access and chip type, RTC core, NVMEM registration through RTC helpers, BCD helpers, and spinlocks.

## Integration Points
Platform code must provide resource layout and may provide custom accessors or pre-mapped `ioaddr`. The RTC NVMEM size is `pdata->offset`, leaving the register block outside NVMEM exposure. IRQ support is optional; without an IRQ, alarm read/set returns `-EIO` and variants M48T02/M48T08 clear alarm support.

## Risks
The NVMEM callbacks ignore the supplied `offset` and loop from register zero, which is an important behavior to verify against the intended API contract. Platform data is central and mistakes in type or offset can expose wrong memory or misplace RTC registers. Alarm matching uses special values and partial validation, and century handling only applies to M48T59.

## Test and Build Signals
Build should include RTC, NVMEM, and platform support. Runtime checks should cover MMIO and custom accessor paths, NVMEM read/write offsets, battery proc output, alarm feature clearing for no-IRQ or non-alarm variants, and BCD time round-trips through the platform-provided offset.
