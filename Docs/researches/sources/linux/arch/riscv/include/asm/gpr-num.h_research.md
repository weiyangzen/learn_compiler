# Research: sources/linux/arch/riscv/include/asm/gpr-num.h

## Purpose
This header provides instruction encoding and assembler support for the RISC-V Linux port, with its visible interface centered on `__ASM_GPR_NUM_H`, `__DEFINE_ASM_GPR_NUMS`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `__ASM_GPR_NUM_H`, `__DEFINE_ASM_GPR_NUMS`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  __ASM_GPR_NUM_H, ifdef  __ASSEMBLER__.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.

## Integration Points
Integration happens through macro-based inclusion sites using `__ASM_GPR_NUM_H`, `__DEFINE_ASM_GPR_NUMS`. In practice this places the file inside the RISC-V instruction encoding and assembler support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
