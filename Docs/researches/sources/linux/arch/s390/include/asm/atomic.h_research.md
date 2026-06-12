# Research: sources/linux/arch/s390/include/asm/atomic.h

## Purpose
Exports the high-level atomic API implementation for s390 on top of lower-level atomic and compare-exchange primitives. It is the architecture layer that satisfies the generic kernel atomic contract.

## Important APIs/Data Structures
- `__atomic_read()`: visible helper or internal step that shapes how callers use this file.
- `__atomic_set()`: visible helper or internal step that shapes how callers use this file.
- `__atomic_add_barrier()`: visible helper or internal step that shapes how callers use this file.
- `__atomic_add()`: visible helper or internal step that shapes how callers use this file.
- `__atomic_add_const()`: visible helper or internal step that shapes how callers use this file.
- `__atomic_add_and_test_barrier()`: visible helper or internal step that shapes how callers use this file.
- `__ARCH_S390_ATOMIC__`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `arch_atomic_read`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/compiler.h>`, `<linux/types.h>`, `<asm/atomic_ops.h>`, `<asm/barrier.h>`, `<asm/cmpxchg.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `__atomic_read`, `__atomic_set`, `__atomic_add_barrier`, `__atomic_add`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Inline asm and ordering primitives must preserve exact architecture semantics; subtle changes can break lock-free callers in ways tests rarely isolate.
- These interfaces are consumed widely, so even source-compatible macro changes can alter code generation or memory ordering across the kernel.
- Many helpers are header-only, which shifts most validation to compile/runtime behavior rather than a single linkable unit.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__ARCH_S390_ATOMIC__`, `arch_atomic_read`, `arch_atomic_set`, `arch_atomic_add_return`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
