# Research: sources/linux/drivers/platform/x86/amd/x3d_vcache.c

## Purpose

`x3d_vcache.c` implements the AMD 3D V-Cache Performance Optimizer platform driver. It exposes a sysfs attribute that switches firmware between frequency-optimized and cache-optimized operating modes through an ACPI `_DSM`.

## Important APIs/Data Structures

- Module parameter `x3d_mode` selects the initial mode, defaulting to `frequency`.
- `amd_x3d_mode_strings[]` defines the user-visible mode names: `frequency` and `cache`.
- `struct amd_x3d_dev` stores the device pointer, ACPI handle, mutex, and current mode.
- `amd_x3d_mode_switch()` sends the selected mode to firmware with `_DSM` function `DSM_SET_X3D_MODE`.
- `amd_x3d_mode_show()` and `amd_x3d_mode_store()` back the `amd_x3d_mode` sysfs attribute.
- `amd_x3d_probe()` validates ACPI support, allocates state, initializes the mutex, validates the initial module parameter, and applies it.

## Control Flow

The ACPI platform driver matches `AMDI0101`. Probe rejects devices without an ACPI handle or without the expected `_DSM` function bit. It then allocates `struct amd_x3d_dev`, stores it as platform driver data, validates the `x3d_mode` module parameter against `amd_x3d_mode_strings`, and calls `amd_x3d_mode_switch()`.

A sysfs write parses the requested string with `sysfs_match_string()` and calls `amd_x3d_mode_switch()`. The switch path serializes with `data->lock`, evaluates the `_DSM` with the integer mode index, updates `curr_mode`, and frees the ACPI object. Resume reads the current cached mode and reapplies it to firmware.

## Dependencies

The file depends on ACPI `_DSM` support, platform device matching, device-managed allocation and mutex initialization, sysfs attribute groups, and PM sleep helpers. No project-local headers are used; all interfaces come from Linux kernel headers.

## Integration Points

The primary integration point is the sysfs group attached to the platform driver's device through `.dev_groups = amd_x3d_groups`, exposing `amd_x3d_mode`. Firmware integration is the ACPI GUID `dff8e55f-bcfd-46fb-ba0a-efd0450f34ee` with revision `0` and function `1`. Power management integration is the resume callback that restores the cached mode.

## Risks

`amd_x3d_mode_switch()` treats a non-NULL ACPI object as success and does not inspect return type or firmware status, so firmware-side rejection could be missed if represented in the returned object. The cached `curr_mode` is updated immediately after `_DSM` returns an object. Invalid module parameters fail probe, making the device unavailable until module parameters are corrected. Only two mode strings are accepted, so firmware extensions require code changes.

## Test/Build Signals

Build coverage requires ACPI and platform driver support. Runtime signals include a bound `amd_x3d_vcache` platform device for `AMDI0101`, presence of `amd_x3d_mode`, successful reads returning `frequency` or `cache`, successful writes to both values, rejection of invalid strings, and resume reapplication of the selected mode.
