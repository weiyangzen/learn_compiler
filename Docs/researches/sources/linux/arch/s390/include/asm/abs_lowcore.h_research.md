# Research: sources/linux/arch/s390/include/asm/abs_lowcore.h

## Purpose
Provides helpers to map and unmap the absolute lowcore area for the current CPU. This is a small but sensitive interface because lowcore is the architecture-defined per-CPU control block used by interrupt and entry code.

## Important APIs/Data Structures
- `abs_lowcore_map()`: visible helper or internal step that shapes how callers use this file.
- `abs_lowcore_unmap()`: visible helper or internal step that shapes how callers use this file.
- `put_cpu()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_ABS_LOWCORE_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `ABS_LOWCORE_MAP_SIZE`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/smp.h>`, `<asm/lowcore.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `abs_lowcore_map`, `abs_lowcore_unmap`, `put_cpu`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Translation and control-register helpers are tightly coupled to low-level entry/MM code, making misuse catastrophic rather than recoverable.
- Bitfield mistakes can be silent until a rare address-space or fault path executes.
- Some helpers manipulate interrupt or preemption state, so call-site context rules matter.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_ABS_LOWCORE_H`, `ABS_LOWCORE_MAP_SIZE`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
