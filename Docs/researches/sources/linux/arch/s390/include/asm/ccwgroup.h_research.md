# Research: sources/linux/arch/s390/include/asm/ccwgroup.h

## Purpose
Defines the grouping layer built on top of individual CCW devices. It lets drivers manage logical devices composed from multiple underlying channel-attached devices.

## Important APIs/Data Structures
- `struct ccw_device`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct ccw_driver`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct ccwgroup_device`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct mutex`: named data layout or tagged type defined here and consumed by other s390 code.
- `ccwgroup_driver_register()`: visible helper or internal step that shapes how callers use this file.
- `ccwgroup_driver_unregister()`: visible helper or internal step that shapes how callers use this file.
- `ccwgroup_set_online()`: visible helper or internal step that shapes how callers use this file.
- `ccwgroup_set_offline()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- No direct includes; the file is largely self-contained and intended to be included from already-prepared compilation units.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `ccwgroup_driver_register`, `ccwgroup_driver_unregister`, `ccwgroup_set_online`, `ccwgroup_set_offline`, `struct ccw_device`, `struct ccw_driver`, `struct ccwgroup_device`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Most structures mirror hardware formats, so endianness, packing, and reserved bits must remain stable.
- The header coordinates multiple subsystems and drivers, increasing the blast radius of API changes.
- Many entry points depend on privileged instructions or platform state that generic test environments do not exercise.

## Test/Build Signals
Compile-time signal is the macro surface, especially `S390_CCWGROUP_H`, `to_ccwgroupdev`, `to_ccwgroupdrv`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
