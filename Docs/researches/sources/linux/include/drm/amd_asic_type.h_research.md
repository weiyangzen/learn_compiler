# Research: sources/linux/include/drm/amd_asic_type.h

## Purpose
This header enumerates AMD GPU ASIC families and declares shared ASIC naming and quirk structures.

## Important APIs and Data Structures
`enum amd_asic_type` lists CHIP_* identifiers from older families through newer discrete and integrated GPU generations. `amdgpu_asic_name[]` maps types to names. `struct amdgpu_asic_type_quirk` associates a PCI device ID, revision ID, and ASIC type override or quirk.

## Control Flow
AMD GPU probe code identifies PCI devices, maps them to an ASIC type, applies revision/device quirks if needed, and uses the type to select IP blocks, firmware, feature tables, and display behavior.

## Dependencies
The header depends on Linux integer types.

## Integration Points
AMDGPU, display, acceleration, and platform code include this common enum to make family-based decisions across driver modules.

## Risks
Misclassifying an ASIC can load wrong firmware or enable incompatible IP blocks. The enum is a shared ABI within the driver, so ordering/name changes require coordinated updates across switch statements and tables.

## Test and Build Signals
Signals include AMDGPU builds, PCI ID probe tests, expected ASIC names in logs, quirk matching for known revisions, and coverage of switch statements for new enum values.
