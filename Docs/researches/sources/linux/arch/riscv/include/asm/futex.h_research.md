# Research: sources/linux/arch/riscv/include/asm/futex.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`.
- Notable macros/constants: `_ASM_RISCV_FUTEX_H`, `__enable_user_access`, `__disable_user_access`, `__futex_atomic_op`.

## Control Flow
This file exposes behavior through helpers such as `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_FUTEX_H, ifndef  CONFIG_MMU.

## Dependencies
- Direct includes: `linux/futex.h`, `linux/uaccess.h`, `linux/errno.h`, `asm/asm.h`, `asm/asm-extable.h`.
- Important build-time gates: `CONFIG_MMU`.

## Integration Points
Integration happens through callers of `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`; neighbor headers such as `linux/futex.h`, `linux/uaccess.h`, `linux/errno.h`, `asm/asm.h`, `asm/asm-extable.h`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_MMU`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
