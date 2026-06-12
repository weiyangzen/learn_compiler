# Research: sources/linux/arch/s390/include/asm/cmb.h

## Purpose
Declares the channel-measurement-block control and read interfaces. It provides drivers a way to enable, disable, and collect channel measurement data.

## Important APIs/Data Structures
- `struct ccw_device`: named data layout or tagged type defined here and consumed by other s390 code.
- `enable_cmf()`: visible helper or internal step that shapes how callers use this file.
- `disable_cmf()`: visible helper or internal step that shapes how callers use this file.
- `__disable_cmf()`: visible helper or internal step that shapes how callers use this file.
- `cmf_read()`: visible helper or internal step that shapes how callers use this file.
- `cmf_readall()`: visible helper or internal step that shapes how callers use this file.
- `S390_CMB_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<uapi/asm/cmb.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `enable_cmf`, `disable_cmf`, `__disable_cmf`, `cmf_read`, `struct ccw_device`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Most structures mirror hardware formats, so endianness, packing, and reserved bits must remain stable.
- The header coordinates multiple subsystems and drivers, increasing the blast radius of API changes.
- Many entry points depend on privileged instructions or platform state that generic test environments do not exercise.

## Test/Build Signals
Compile-time signal is the macro surface, especially `S390_CMB_H`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
