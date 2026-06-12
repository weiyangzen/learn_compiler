# Research: sources/linux/drivers/gpu/drm/imagination/pvr_device_info.h

## Purpose
This header defines the storage layout for PowerVR hardware features, quirks, and enhancements populated from firmware device information.

## Important APIs/data structures
`struct pvr_device_features` contains boolean `has_*` fields and value fields for hardware capabilities such as compute, FBCDC, tile sizes, bus width, cacheline size, firmware processor type, and many Rogue/XE features. `struct pvr_device_quirks` contains BRN booleans. `struct pvr_device_enhancements` contains ERN booleans. Public setters map firmware bitmasks into these structures. The header also defines META core type constants and a small anonymous enum for feature IDs exposed to UAPI query helpers.

## Control flow
Firmware parsing code fills these structures during device initialization. Runtime code tests booleans and reads values through `PVR_HAS_FEATURE()` and `PVR_FEATURE_VALUE()`.

## Dependencies
It includes Linux types and forward-declares `struct pvr_device`.

## Integration points
The structures are embedded in `struct pvr_device`, consumed by device setup, ioctl query responses, stream validation, queue/job code, and power/safety handling.

## Risks
Adding a firmware feature requires updating this structure and the mapping table in the C file. Misaligned type widths for value fields can corrupt feature reads.

## Test/build signals
Compilation plus mapping `BUILD_BUG_ON()` checks in the C file are key signals. Runtime signal is correct feature-dependent behavior and UAPI feature/quirk/enhancement reporting.
