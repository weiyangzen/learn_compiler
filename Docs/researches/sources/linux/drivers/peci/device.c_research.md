# Research: sources/linux/drivers/peci/device.c

## Purpose
This file implements PECI target device discovery, initialization, destruction, and PECI driver registration. It detects CPU devices at valid PECI addresses, reads CPU identity metadata, creates driver-model devices on the PECI bus, and provides registration helpers for PECI client drivers.

## Important APIs/Data Structures
- `peci_device_create()` validates an address, avoids duplicates, pings the device, initializes metadata, names the device, and adds it to the bus.
- `peci_device_destroy()` serializes device removal and prevents double unregister.
- `__peci_driver_register()` and `peci_driver_unregister()` wrap driver core registration for `struct peci_driver`.
- `peci_get_cpu_id()` reads package config CPU ID.
- `peci_get_revision()` reads DIB and extracts PECI revision.
- `peci_device_info_init()` populates `info.x86_vfm`, `info.peci_revision`, and `info.socket_id`.

## Control Flow
Discovery starts with `peci_device_create()`. The function checks the address range, scans existing controller children for the same address, performs a zero-length PECI ping through the controller transfer callback, and ignores expected absence/timeouts. If present, it allocates and initializes a `struct peci_device`, reads CPU ID and DIB through request helpers, derives x86 family/model, assigns a socket ID from the address offset, sets the device name, and calls `device_add()`.

## Dependencies
This file depends on PECI request helpers for GetDIB and RdPkgConfig, the bus/controller types from `core.c`, sysfs attribute groups from `sysfs.c`, and x86 VFM encoding macros from `linux/peci-cpu.h`.

## Integration Points
Controller scans call `peci_device_create()`. Sysfs removal and controller teardown call `peci_device_destroy()`. PECI client modules use `module_peci_driver()` from `internal.h`, which delegates to `__peci_driver_register()` in this file.

## Risks
Detection intentionally treats `-EIO` and `-ETIMEDOUT` as "not present for now", which avoids probe failures but can hide transient host-state problems. Metadata reads happen before `device_add()`, so CPUs that respond to ping but fail CPU ID or DIB reads are not represented. The global delete mutex prevents double unregister between sysfs and controller removal, but the `deleted` flag must remain consistent with device lifetime.

## Test/Build Signals
Build signals include exported `PECI` namespace symbols and correct linkage with `internal.h`. Runtime signals include successful ping discovery, device names of the form `<controller>-<addr>`, populated sysfs remove attributes, driver binding based on `x86_vfm`, and safe repeated removal attempts.
