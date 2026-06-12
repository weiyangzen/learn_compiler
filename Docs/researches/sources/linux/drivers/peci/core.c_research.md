# Research: sources/linux/drivers/peci/core.c

## Purpose
This file provides the PECI bus core. It creates controller devices, registers the `peci` bus type, scans the standard PECI CPU address range, matches PECI devices to PECI drivers by CPU vendor-family-model, and exports controller registration for hardware controller drivers.

## Important APIs/Data Structures
- `peci_bus_type` defines bus name, match, probe, remove, and bus sysfs groups.
- `peci_controller_type` supplies controller release cleanup.
- `devm_peci_controller_add()` allocates, names, initializes, registers, and devm-unregisters a controller.
- `peci_controller_scan_devices()` probes addresses from `PECI_BASE_ADDR` through `PECI_DEVICE_NUM_MAX`.
- `peci_bus_match_device_id()` matches `struct peci_device_id.x86_vfm` against `device->info.x86_vfm`.

## Control Flow
Module init registers the `peci` bus. A controller driver calls `devm_peci_controller_add()` during probe. The helper validates the `.xfer` callback, allocates an ID with IDA, initializes the controller device, enables runtime PM without callbacks, inherits the firmware node, adds the device, registers a devm cleanup action, and starts a best-effort scan. Driver binding later uses the bus match callback to compare the detected CPU model against each PECI driver's ID table, then calls the driver's `probe`.

## Dependencies
The core depends on the driver model, IDA allocation, firmware node handling, runtime PM helpers, and internal device/sysfs functions declared in `internal.h`. Controller drivers must provide a valid `struct peci_controller_ops` with `.xfer`.

## Integration Points
`devm_peci_controller_add()` is exported in namespace `PECI` for controller drivers. `peci_bus_type` is shared with device creation, sysfs rescan, and PECI driver registration. Controller removal walks child PECI devices in reverse and destroys them before unregistering the controller device.

## Risks
Initial scan failures are intentionally ignored after controller registration, so missing target devices may only be surfaced through rescan or dependent driver absence. Firmware node reference ownership is split between `device_set_node()` and explicit `fwnode_handle_put()`, so error paths must stay aligned. The bus match assumes every PECI driver supplies an ID table, enforced in `device.c`.

## Test/Build Signals
Build signals include successful `PECI` namespace exports and linkage with `device.c` and `sysfs.c`. Runtime signals include `bus_register()` success, `peci-N` controller devices, child device creation during scan, driver binding for supported `x86_vfm` values, and clean child/controller teardown on platform driver removal.
