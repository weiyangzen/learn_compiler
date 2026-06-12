# Research: sources/linux/arch/riscv/include/asm/atomic.h

## Purpose
This header provides atomic operations and ordering primitives for the RISC-V Linux port, with its visible interface centered on `arch_atomic_read`, `arch_atomic_set`, `arch_atomic64_read`, `arch_atomic64_set`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `arch_atomic_read`, `arch_atomic_set`, `arch_atomic64_read`, `arch_atomic64_set`, `ATOMIC_OPS`, `arch_atomic64_fetch_add_unless`, `arch_atomic_inc_unless_negative`, `arch_atomic_dec_unless_positive`, `arch_atomic_dec_if_positive`, `arch_atomic64_inc_unless_negative`.
- Notable macros/constants: `_ASM_RISCV_ATOMIC_H`, `__atomic_acquire_fence`, `__atomic_release_fence`, `ATOMIC64_INIT`, `ATOMIC_OP`, `ATOMIC_OPS`, `ATOMIC_FETCH_OP`, `ATOMIC_OP_RETURN`, `arch_atomic_add_return_relaxed`, `arch_atomic_sub_return_relaxed`, `arch_atomic_add_return`, `arch_atomic_sub_return`.

## Control Flow
This file exposes behavior through helpers such as `arch_atomic_read`, `arch_atomic_set`, `arch_atomic64_read`, `arch_atomic64_set`, `ATOMIC_OPS`, `arch_atomic64_fetch_add_unless`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_ATOMIC_H, ifdef  CONFIG_GENERIC_ATOMIC64, if  (__riscv_xlen < 64), ifndef  CONFIG_GENERIC_ATOMIC64, ifdef  CONFIG_GENERIC_ATOMIC64, ifdef  CONFIG_GENERIC_ATOMIC64.

## Dependencies
- Direct includes: `asm-generic/atomic64.h`, `asm/cmpxchg.h`.
- Important build-time gates: `CONFIG_GENERIC_ATOMIC64`.

## Integration Points
Integration happens through callers of `arch_atomic_read`, `arch_atomic_set`, `arch_atomic64_read`, `arch_atomic64_set`, `ATOMIC_OPS`; neighbor headers such as `asm-generic/atomic64.h`, `asm/cmpxchg.h`. In practice this places the file inside the RISC-V atomic operations and ordering primitives layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_GENERIC_ATOMIC64`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `arch_atomic_read`, `arch_atomic_set`, `arch_atomic64_read`, `arch_atomic64_set`, `ATOMIC_OPS`, `arch_atomic64_fetch_add_unless`.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
