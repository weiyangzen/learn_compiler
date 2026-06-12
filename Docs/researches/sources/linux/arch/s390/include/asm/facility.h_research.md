# Research: sources/linux/arch/s390/include/asm/facility.h

## Purpose
Provides helpers for querying and caching s390 facility bits with optional runtime patching integration. It is a central dependency for feature-gated code across the architecture.

## Important APIs/Data Structures
- `__test_facility_constant()`: visible helper or internal step that shapes how callers use this file.
- `__test_facility()`: visible helper or internal step that shapes how callers use this file.
- `memcpy()`: visible helper or internal step that shapes how callers use this file.
- `memset()`: visible helper or internal step that shapes how callers use this file.
- `preempt_disable()`: visible helper or internal step that shapes how callers use this file.
- `__stfle()`: visible helper or internal step that shapes how callers use this file.
- `__ASM_FACILITY_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `MAX_FACILITY_BIT`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<asm/facility-defs.h>`, `<linux/minmax.h>`, `<linux/string.h>`, `<linux/types.h>`, `<linux/preempt.h>`, `<asm/alternative.h>`, `<asm/lowcore.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `__test_facility_constant`, `__test_facility`, `memcpy`, `memset`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Translation and control-register helpers are tightly coupled to low-level entry/MM code, making misuse catastrophic rather than recoverable.
- Bitfield mistakes can be silent until a rare address-space or fault path executes.
- Some helpers manipulate interrupt or preemption state, so call-site context rules matter.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__ASM_FACILITY_H`, `MAX_FACILITY_BIT`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
