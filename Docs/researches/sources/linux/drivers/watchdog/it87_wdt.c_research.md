# Research: sources/linux/drivers/watchdog/it87_wdt.c

## Purpose
Modern watchdog-core driver for many ITE IT87xx EC/LPC Super-I/O watchdogs. It detects chip variants, configures timeout units, handles DMI quirks, and registers a `watchdog_device`.

## Important APIs/data structures
- Super-I/O helpers reserve `0x2e/0x2f`, enter config mode, select logical devices, and access indexed registers.
- `chip_type` and `max_units` describe detected hardware width and supported timeout range.
- Static `wdt_dev` uses `wdt_ops` with start, stop, and set_timeout.
- `it87_quirks` can route watchdog output through PWRGD for specific DMI systems.

## Control flow
Init enters Super-I/O mode, reads chip ID/revision, selects supported timeout capacity, applies chip-specific WDT control setup and DMI quirks, detects watchdogs left running by firmware, validates/rounds the module timeout, then registers the watchdog. Start writes the timeout. Stop writes zero. Set-timeout rounds values above `max_units` to minute granularity, updates the watchdog timeout, and reprograms hardware if already running.

## Dependencies
Depends on DMI, x86 I/O ports, request-muxed Super-I/O access, watchdog core, and reboot-stop helper.

## Integration points
Registers with watchdog core as identity `IT87 WDT`; userspace sees the standard watchdog device. DMI quirks integrate board-specific output routing through EC logical device register `SCR1`.

## Risks
Timeout granularity changes from seconds to minutes above `max_units`, so requested values are rounded. Chip detection must reject unsupported or unknown IDs to avoid unsafe register writes. Test mode disables reset output. PWRGD routing is board-specific and DMI-gated.

## Test/build signals
Build with DMI, I/O ports, and watchdog core. Runtime validation includes chip ID/revision log, firmware-left-running detection, timeout rounding, stop-on-reboot behavior, and quirks on listed systems.
