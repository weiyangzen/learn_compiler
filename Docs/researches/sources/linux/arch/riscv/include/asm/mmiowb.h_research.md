# Research: sources/linux/arch/riscv/include/asm/mmiowb.h

## Purpose
This header provides MMIO and low-level device access for the RISC-V Linux port, with its visible interface centered on `_ASM_RISCV_MMIOWB_H`, `mmiowb`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `_ASM_RISCV_MMIOWB_H`, `mmiowb`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_MMIOWB_H.

## Dependencies
- Direct includes: `linux/smp.h`, `asm-generic/mmiowb.h`.

## Integration Points
Integration happens through neighbor headers such as `linux/smp.h`, `asm-generic/mmiowb.h`; macro-based inclusion sites using `_ASM_RISCV_MMIOWB_H`, `mmiowb`. In practice this places the file inside the RISC-V MMIO and low-level device access layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
