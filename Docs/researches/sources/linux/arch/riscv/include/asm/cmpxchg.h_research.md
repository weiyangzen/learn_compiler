# Research: sources/linux/arch/riscv/include/asm/cmpxchg.h

## Purpose
This header provides atomic operations and ordering primitives for the RISC-V Linux port, with its visible interface centered on `__cmpwait`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `__cmpwait`.
- Notable macros/constants: `_ASM_RISCV_CMPXCHG_H`, `__arch_xchg_masked`, `__arch_xchg`, `_arch_xchg`, `arch_xchg_relaxed`, `arch_xchg_acquire`, `arch_xchg_release`, `arch_xchg`, `xchg32`, `xchg64`, `__arch_cmpxchg_masked`, `__arch_cmpxchg`.

## Control Flow
This file exposes behavior through helpers such as `__cmpwait`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_CMPXCHG_H, if  defined(CONFIG_64BIT) && defined(CONFIG_RISCV_ISA_ZACAS) && defined(CONFIG_TOOLCHAIN_HAS_ZACAS), ifdef  CONFIG_RISCV_ISA_ZAWRS, if  __riscv_xlen == 64.

## Dependencies
- Direct includes: `linux/bug.h`, `asm/alternative-macros.h`, `asm/fence.h`, `asm/hwcap.h`, `asm/insn-def.h`, `asm/cpufeature-macros.h`, `asm/processor.h`, `asm/errata_list.h`.
- Important build-time gates: `CONFIG_64BIT`, `CONFIG_RISCV_ISA_ZACAS`, `CONFIG_TOOLCHAIN_HAS_ZACAS`, `CONFIG_RISCV_ISA_ZAWRS`.

## Integration Points
Integration happens through callers of `__cmpwait`; neighbor headers such as `linux/bug.h`, `asm/alternative-macros.h`, `asm/fence.h`, `asm/hwcap.h`, `asm/insn-def.h`. In practice this places the file inside the RISC-V atomic operations and ordering primitives layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_64BIT`, `CONFIG_RISCV_ISA_ZACAS`, `CONFIG_TOOLCHAIN_HAS_ZACAS`, `CONFIG_RISCV_ISA_ZAWRS`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `__cmpwait`.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
