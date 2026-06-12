# Research: sources/linux/drivers/hwmon/sch56xx-common.c

## Purpose
This file provides shared infrastructure for SMSC SCH56xx hwmon drivers. It discovers supported Super-I/O devices, implements mailbox virtual-register access, supplies a regmap bus wrapper, and registers a watchdog device over the same virtual-register transport.

## Important APIs/Data Structures
- `sch56xx_read_virtual_reg*()` and `sch56xx_write_virtual_reg()` are exported virtual-register accessors.
- `devm_regmap_init_sch56xx()` creates a regmap backed by mailbox reads/writes and a caller-provided mutex.
- `sch56xx_watchdog_register()` creates and registers a watchdog device using cached watchdog registers.
- `sch56xx_find()` probes Super-I/O ports `0x4e` and `0x2e`, validates device ID, logical-device enablement, and base I/O address.
- `sch56xx_send_cmd()` implements the mailbox packet and polling algorithm.

## Control Flow
Module init probes known Super-I/O addresses, selects the embedded-controller logical device, checks activation and address, and registers a simple platform device named `sch5627` or `sch5636`. Child drivers use exported helpers to access virtual registers. Regmap operations lock the caller's mutex around virtual-register transactions. Watchdog registration reads control/output registers, optionally requires BIOS-enabled output, initializes watchdog limits and nowayout behavior, and registers a devm watchdog device. Module exit unregisters the platform device.

## Dependencies
The file depends on x86-style I/O port operations, ACPI resource conflict checks, platform devices, regmap, watchdog core, mutexes, delays, module parameters, and the local SCH56xx header.

## Integration Points
It is the discovery and transport layer for `sch5627.c` and `sch5636.c`. It exports symbols consumed by those modules, creates their platform devices, and exposes a watchdog side function sharing their I/O lock.

## Risks
Mailbox access uses low-level port I/O and polling; timing or contention errors return `-EIO`. A single static `sch56xx_pdev` means only one discovered SCH56xx device is represented. `devm_regmap_init_sch56xx()` checks `reg_bits` and `val_bits` with `&&`, so configurations with only one wrong field would not be rejected by that guard. Watchdog start/stop behavior reflects hardware that is always counting but may have reset output disabled.

## Test/Build Signals
Build should confirm exported symbols resolve for SCH5627/SCH5636. Runtime tests should cover both Super-I/O probe addresses, ACPI resource conflict handling, virtual 8/12/16-bit reads, regmap reads/writes under lock, watchdog nowayout and timeout changes, and module unload platform-device cleanup.
