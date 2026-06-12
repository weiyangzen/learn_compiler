# Research: sources/linux/drivers/remoteproc/wkup_m3_rproc.c

## Purpose

This file implements the remoteproc driver for TI AMx3 Wakeup M3 processors. It registers a read-only, non-autoboot remoteproc instance, maps the Wakeup M3 UMEM and DMEM regions, translates M3 device addresses for firmware loading, and controls reset through either the reset framework or legacy platform data callbacks.

## Important APIs/Data Structures

- `struct wkup_m3_mem` stores CPU virtual address, bus address, M3 device address, and size for each internal memory region.
- `struct wkup_m3_rproc` stores the `struct rproc`, platform device, two memory descriptors, and optional reset control.
- `wkup_m3_rproc_ops` provides `start`, `stop`, and `da_to_va`.
- `WKUPM3_MEM_MAX` fixes the driver to two regions, processed as `umem` then `dmem`.

## Control Flow

`wkup_m3_rproc_probe()` reads the `ti,pm-firmware` firmware name, enables runtime PM, allocates an rproc named `wkup_m3`, disables autoboot, marks sysfs as read-only, obtains an optional shared reset named `rstctrl`, and falls back to platform reset callbacks if no reset controller is present.

The probe maps the `umem` and `dmem` resources with `devm_ioremap_resource()`. It computes Wakeup M3 device addresses by subtracting the bus address of `umem`, because UMEM appears at address zero from the M3 view and DMEM is relative to that offset. Finally, it stores the rproc in driver data and calls `devm_rproc_add()`.

`start()` deasserts reset, and `stop()` asserts reset. If the reset controller is absent, both callbacks use platform data callbacks. `da_to_va()` linearly scans the two mapped regions and returns the mapped pointer for a requested device-address range.

## Dependencies

The driver depends on platform devices, OF address parsing, remoteproc, reset control, runtime PM, and optional `linux/platform_data/wkup_m3.h` reset callbacks.

## Integration Points

- Device tree compatibles are `ti,am3352-wkup-m3` and `ti,am4372-wkup-m3`.
- Required device-tree data includes `ti,pm-firmware`, named memory resources `umem` and `dmem`, and address cells retrievable through `of_get_address()`.
- Runtime PM is held active for the lifetime of the device through a devm cleanup action.
- Remoteproc users can load firmware but sysfs control is read-only and autoboot is disabled, reflecting the power-management firmware role.

## Risks

- `of_get_address()` return is dereferenced without an explicit null check; malformed address resources could crash probe.
- The reset fallback requires complete platform data; partial callbacks are rejected.
- `da + len` arithmetic in `da_to_va()` is not explicitly overflow-guarded.
- Runtime PM suspend always returns `-EBUSY`, so system expectations must account for this processor staying active while managed.

## Test/Build Signals

Build requires remoteproc, reset, OF, runtime PM, and Wakeup M3 platform data definitions. Runtime signals include successful mapping of `umem` before `dmem`, `rproc_add` success, reset assertion/deassertion success, and correct firmware address translation into UMEM/DMEM. There are no local unit tests in this file.
