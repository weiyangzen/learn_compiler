# Research: sources/linux/arch/s390/include/asm/airq.h

## Purpose
Declares the adapter-interrupt registration model and interrupt-vector helper structures used by s390 I/O subsystems. It is the contract between low-level interrupt delivery and drivers that manage adapter interrupts.

## Important APIs/Data Structures
- `struct airq_struct`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct hlist_node`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct airq_iv`: named data layout or tagged type defined here and consumed by other s390 code.
- `register_adapter_interrupt()`: visible helper or internal step that shapes how callers use this file.
- `unregister_adapter_interrupt()`: visible helper or internal step that shapes how callers use this file.
- `airq_iv_release()`: visible helper or internal step that shapes how callers use this file.
- `airq_iv_alloc()`: visible helper or internal step that shapes how callers use this file.
- `airq_iv_free()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/bit_spinlock.h>`, `<linux/dma-mapping.h>`, `<asm/tpi.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `register_adapter_interrupt`, `unregister_adapter_interrupt`, `airq_iv_release`, `airq_iv_alloc`, `struct airq_struct`, `struct hlist_node`, `struct airq_iv`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Most structures mirror hardware formats, so endianness, packing, and reserved bits must remain stable.
- The header coordinates multiple subsystems and drivers, increasing the blast radius of API changes.
- Many entry points depend on privileged instructions or platform state that generic test environments do not exercise.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_AIRQ_H`, `AIRQ_PTR_ALLOCATED`, `AIRQ_IV_ALLOC`, `AIRQ_IV_BITLOCK`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
