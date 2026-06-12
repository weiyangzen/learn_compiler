# Research: sources/linux/drivers/gpu/drm/xe/xe_survivability_mode_types.h

## Purpose
Defines survivability scratch-register identifiers, mode type values, and persistent survivability state.

## Important APIs/Data Structures
`enum scratch_reg` names capability, postcode, overflow, and aux info scratch registers. `enum xe_survivability_type` distinguishes boot and runtime modes. `struct xe_survivability` stores scratch snapshots, boot status, mode flag, type, FDO mode, and breadcrumb version.

## Control Flow
The implementation fills `info[]` from PCODE scratch registers, derives version/FDO/boot status, and exposes nonzero entries through sysfs.

## Dependencies
Depends on Linux limits and integer types.

## Integration Points
Embedded in `xe_device` and consumed by survivability mode implementation, sysfs attribute visibility, and boot/runtime checks.

## Risks
The `info[]` array is indexed directly by `enum scratch_reg`; adding registers requires keeping enum order, sysfs attributes, and visibility logic aligned.

## Test/Build Signals
Build confirms type availability. Runtime tests should validate scratch index mapping and sysfs visibility for each populated register.
