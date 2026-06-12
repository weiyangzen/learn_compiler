# Research: sources/linux/arch/s390/include/asm/cmpxchg.h

## Purpose
Implements compare-exchange and exchange primitives for s390, including width-specific variants and fallbacks. It is a cornerstone for lock-free code and higher-level atomics.

## Important APIs/Data Structures
- `__cmpxchg_called_with_bad_pointer()`: visible helper or internal step that shapes how callers use this file.
- `__xchg_called_with_bad_pointer()`: visible helper or internal step that shapes how callers use this file.
- `__arch_xchg1()`: visible helper or internal step that shapes how callers use this file.
- `__arch_xchg2()`: visible helper or internal step that shapes how callers use this file.
- `likely()`: visible helper or internal step that shapes how callers use this file.
- `__ASM_CMPXCHG_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `arch_cmpxchg`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `arch_cmpxchg64`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/mmdebug.h>`, `<linux/types.h>`, `<linux/bug.h>`, `<asm/asm.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `__cmpxchg_called_with_bad_pointer`, `__xchg_called_with_bad_pointer`, `__arch_xchg1`, `__arch_xchg2`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Inline asm and ordering primitives must preserve exact architecture semantics; subtle changes can break lock-free callers in ways tests rarely isolate.
- These interfaces are consumed widely, so even source-compatible macro changes can alter code generation or memory ordering across the kernel.
- Many helpers are header-only, which shifts most validation to compile/runtime behavior rather than a single linkable unit.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__ASM_CMPXCHG_H`, `arch_cmpxchg`, `arch_cmpxchg64`, `arch_cmpxchg_local`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
