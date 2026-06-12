# Research: sources/linux/arch/s390/include/asm/atomic_ops.h

## Purpose
Implements the low-level inline-assembly atomic primitives used by higher-level atomics. The header is performance- and memory-order-sensitive because it is the bottom of the atomic stack.

## Important APIs/Data Structures
- `__ARCH_S390_ATOMIC_OPS__`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__ATOMIC_OP`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__ATOMIC_OPS`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__ATOMIC_CONST_OP`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__ATOMIC_CONST_OPS`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__ATOMIC64_OP`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/limits.h>`, `<asm/march.h>`, `<asm/asm.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is purely through inclusion: other compilation units include this header to pick up architecture constants or build annotations.

## Risks
- Inline asm and ordering primitives must preserve exact architecture semantics; subtle changes can break lock-free callers in ways tests rarely isolate.
- These interfaces are consumed widely, so even source-compatible macro changes can alter code generation or memory ordering across the kernel.
- Many helpers are header-only, which shifts most validation to compile/runtime behavior rather than a single linkable unit.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__ARCH_S390_ATOMIC_OPS__`, `__ATOMIC_OP`, `__ATOMIC_OPS`, `__ATOMIC_CONST_OP`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
