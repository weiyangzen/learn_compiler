# Research: sources/linux/arch/s390/include/asm/eadm.h

## Purpose
Declares the EADM/SCM device-driver interface, request blocks, and event model for storage-class memory operations. It is the contract for asynchronous move and event handling in that subsystem.

## Important APIs/Data Structures
- `struct arqb`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct arsb`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct msb`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct aidaw`: named data layout or tagged type defined here and consumed by other s390 code.
- `scm_driver_register()`: visible helper or internal step that shapes how callers use this file.
- `scm_driver_unregister()`: visible helper or internal step that shapes how callers use this file.
- `eadm_start_aob()`: visible helper or internal step that shapes how callers use this file.
- `scm_irq_handler()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/types.h>`, `<linux/device.h>`, `<linux/blk_types.h>`, `<asm/dma-types.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `scm_driver_register`, `scm_driver_unregister`, `eadm_start_aob`, `scm_irq_handler`, `struct arqb`, `struct arsb`, `struct msb`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Most structures mirror hardware formats, so endianness, packing, and reserved bits must remain stable.
- The header coordinates multiple subsystems and drivers, increasing the blast radius of API changes.
- Many entry points depend on privileged instructions or platform state that generic test environments do not exercise.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_EADM_H`, `ARQB_CMD_MOVE`, `EQC_WR_PROHIBIT`, `MSB_OC_CLEAR`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
