# Research: sources/linux/drivers/misc/pvpanic/pvpanic-mmio.c

## Purpose
Implements the platform/MMIO front-end for pvpanic devices and hands the mapped event register to the common pvpanic core.

## Important APIs/Data Structures
The main entry point is `pvpanic_mmio_probe()`. Match tables cover OF `qemu,pvpanic-mmio` and ACPI `QEMU0001`. Driver `dev_groups` points at `pvpanic_dev_groups`.

## Control Flow
Probe obtains the first memory or I/O resource. I/O resources are mapped with `devm_ioport_map()`, memory resources with `devm_ioremap_resource()`. The resulting base pointer is passed to `devm_pvpanic_probe()`.

## Dependencies
Depends on platform-device core, ACPI/OF matching, I/O resource helpers, MMIO/I/O port mapping, and common pvpanic declarations.

## Integration Points
Registers as `pvpanic-mmio` and exposes the common sysfs group through `dev_groups`. The common core handles panic/shutdown events and event selection.

## Risks
Resource type detection must match firmware description. Incorrect mapping size or type would cause event writes to hit the wrong address.

## Test/Build Signals
Runtime signals include successful binding to QEMU MMIO pvpanic devices, `capability`/`events` sysfs files, and host-visible panic or shutdown event writes.
