# Research: sources/linux/arch/s390/include/asm/fcx.h

## Purpose
Defines transport-control-word and related fast-channel structures used by advanced channel I/O paths. It is heavily data-layout oriented and must match hardware expectations exactly.

## Important APIs/Data Structures
- `struct tcw`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct tidaw`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct tsa_iostat`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct tsa_ddpc`: named data layout or tagged type defined here and consumed by other s390 code.
- `tcw_init()`: visible helper or internal step that shapes how callers use this file.
- `tcw_finalize()`: visible helper or internal step that shapes how callers use this file.
- `tcw_set_intrg()`: visible helper or internal step that shapes how callers use this file.
- `tcw_set_data()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/types.h>`, `<asm/dma-types.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `tcw_init`, `tcw_finalize`, `tcw_set_intrg`, `tcw_set_data`, `struct tcw`, `struct tidaw`, `struct tsa_iostat`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Most structures mirror hardware formats, so endianness, packing, and reserved bits must remain stable.
- The header coordinates multiple subsystems and drivers, increasing the blast radius of API changes.
- Many entry points depend on privileged instructions or platform state that generic test environments do not exercise.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_FCX_H`, `TCW_FORMAT_DEFAULT`, `TCW_TIDAW_FORMAT_DEFAULT`, `TCW_FLAGS_INPUT_TIDA`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
