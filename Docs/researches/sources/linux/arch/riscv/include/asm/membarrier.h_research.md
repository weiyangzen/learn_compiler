# Research: sources/linux/arch/riscv/include/asm/membarrier.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `membarrier_arch_switch_mm`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `membarrier_arch_switch_mm`.
- Important data shapes include structs `struct mm_struct`, `struct task_struct`.
- Notable macros/constants: `_ASM_RISCV_MEMBARRIER_H`.

## Control Flow
This file exposes behavior through helpers such as `membarrier_arch_switch_mm`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_MEMBARRIER_H.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.

## Integration Points
Integration happens through callers of `membarrier_arch_switch_mm`; type contracts like `struct mm_struct`, `struct task_struct`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `membarrier_arch_switch_mm`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
