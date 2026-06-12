# Research: sources/linux/arch/riscv/include/asm/fpu.h

## Purpose
This header provides architecture support glue for the RISC-V Linux port, with its visible interface centered on `kernel_fpu_begin`, `kernel_fpu_end`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kernel_fpu_begin`, `kernel_fpu_end`.
- Notable macros/constants: `_ASM_RISCV_FPU_H`, `kernel_fpu_available`.

## Control Flow
This file exposes behavior through helpers such as `kernel_fpu_begin`, `kernel_fpu_end`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_FPU_H.

## Dependencies
- Direct includes: `asm/switch_to.h`.

## Integration Points
Integration happens through callers of `kernel_fpu_begin`, `kernel_fpu_end`; neighbor headers such as `asm/switch_to.h`. In practice this places the file inside the RISC-V architecture support glue layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `kernel_fpu_begin`, `kernel_fpu_end`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
