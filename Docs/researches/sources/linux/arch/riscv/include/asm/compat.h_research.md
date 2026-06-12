# Research: sources/linux/arch/riscv/include/asm/compat.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `is_compat_task`, `is_compat_thread`, `set_compat_task`, `regs_to_cregs`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `is_compat_task`, `is_compat_thread`, `set_compat_task`, `regs_to_cregs`, `cregs_to_regs`.
- Important data shapes include structs `struct thread_info`, `struct compat_user_regs_struct`, `struct pt_regs`.
- Notable macros/constants: `__ASM_COMPAT_H`, `COMPAT_UTS_MACHINE`.

## Control Flow
This file exposes behavior through helpers such as `is_compat_task`, `is_compat_thread`, `set_compat_task`, `regs_to_cregs`, `cregs_to_regs`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __ASM_COMPAT_H.

## Dependencies
- Direct includes: `linux/types.h`, `linux/sched.h`, `asm-generic/compat.h`.

## Integration Points
Integration happens through callers of `is_compat_task`, `is_compat_thread`, `set_compat_task`, `regs_to_cregs`, `cregs_to_regs`; neighbor headers such as `linux/types.h`, `linux/sched.h`, `asm-generic/compat.h`; type contracts like `struct thread_info`, `struct compat_user_regs_struct`, `struct pt_regs`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `is_compat_task`, `is_compat_thread`, `set_compat_task`, `regs_to_cregs`, `cregs_to_regs`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
