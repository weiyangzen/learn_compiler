# Research: sources/linux/arch/riscv/include/asm/barrier.h

## Purpose
This header provides atomic operations and ordering primitives for the RISC-V Linux port, with its visible interface centered on `_ASM_RISCV_BARRIER_H`, `__mb`, `__rmb`, `__wmb`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `_ASM_RISCV_BARRIER_H`, `__mb`, `__rmb`, `__wmb`, `__smp_mb`, `__smp_rmb`, `__smp_wmb`, `smp_mb__after_spinlock`, `__smp_store_release`, `__smp_load_acquire`, `smp_cond_load_relaxed`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_BARRIER_H, ifndef  __ASSEMBLER__, ifdef  CONFIG_RISCV_ISA_ZAWRS.

## Dependencies
- Direct includes: `asm/cmpxchg.h`, `asm/fence.h`, `asm-generic/barrier.h`.
- Important build-time gates: `CONFIG_RISCV_ISA_ZAWRS`.

## Integration Points
Integration happens through neighbor headers such as `asm/cmpxchg.h`, `asm/fence.h`, `asm-generic/barrier.h`; macro-based inclusion sites using `_ASM_RISCV_BARRIER_H`, `__mb`, `__rmb`, `__wmb`, `__smp_mb`. In practice this places the file inside the RISC-V atomic operations and ordering primitives layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_ISA_ZAWRS`, so cross-config architecture builds matter here.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
