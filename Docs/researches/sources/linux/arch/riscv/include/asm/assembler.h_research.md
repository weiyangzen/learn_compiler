# Research: sources/linux/arch/riscv/include/asm/assembler.h

## Purpose
This header provides instruction encoding and assembler support for the RISC-V Linux port, with its visible interface centered on `__ASM_ASSEMBLER_H`, `NT_GNU_PROPERTY_TYPE_0`, `GNU_PROPERTY_RISCV_FEATURE_1_AND`, `GNU_PROPERTY_RISCV_FEATURE_1_ZICFILP`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `__ASM_ASSEMBLER_H`, `NT_GNU_PROPERTY_TYPE_0`, `GNU_PROPERTY_RISCV_FEATURE_1_AND`, `GNU_PROPERTY_RISCV_FEATURE_1_ZICFILP`, `GNU_PROPERTY_RISCV_FEATURE_1_ZICFISS`, `GNU_PROPERTY_RISCV_FEATURE_1_DEFAULT`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  __ASSEMBLER__, ifndef  __ASM_ASSEMBLER_H, if  defined(VDSO_CFI) && (__riscv_xlen == 64), if  defined(VDSO_CFI) && (__riscv_xlen == 64), ifdef  GNU_PROPERTY_RISCV_FEATURE_1_DEFAULT.

## Dependencies
- Direct includes: `asm/asm.h`, `asm/asm-offsets.h`, `asm/csr.h`.

## Integration Points
Integration happens through neighbor headers such as `asm/asm.h`, `asm/asm-offsets.h`, `asm/csr.h`; macro-based inclusion sites using `__ASM_ASSEMBLER_H`, `NT_GNU_PROPERTY_TYPE_0`, `GNU_PROPERTY_RISCV_FEATURE_1_AND`, `GNU_PROPERTY_RISCV_FEATURE_1_ZICFILP`, `GNU_PROPERTY_RISCV_FEATURE_1_ZICFISS`. In practice this places the file inside the RISC-V instruction encoding and assembler support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
