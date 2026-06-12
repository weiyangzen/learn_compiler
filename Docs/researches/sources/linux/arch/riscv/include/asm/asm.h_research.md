# Research: sources/linux/arch/riscv/include/asm/asm.h

## Purpose
This header provides instruction encoding and assembler support for the RISC-V Linux port, with its visible interface centered on `_ASM_RISCV_ASM_H`, `__ASM_STR`, `ASM_INSN_I`, `__REG_SEL`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `_ASM_RISCV_ASM_H`, `__ASM_STR`, `ASM_INSN_I`, `__REG_SEL`, `REG_L`, `REG_S`, `REG_SC`, `REG_AMOSWAP_AQ`, `REG_ASM`, `SZREG`, `LGREG`, `SRLI`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_ASM_H, ifdef  __ASSEMBLER__, ifdef  CONFIG_AS_HAS_INSN, if  __riscv_xlen == 64, elif  __riscv_xlen == 32, if  __SIZEOF_POINTER__ == 8.

## Dependencies
- Direct includes: `asm/asm-offsets.h`.
- Important build-time gates: `CONFIG_AS_HAS_INSN`, `CONFIG_SMP`, `CONFIG_SHADOW_CALL_STACK`, `CONFIG_KPROBES`.

## Integration Points
Integration happens through neighbor headers such as `asm/asm-offsets.h`; macro-based inclusion sites using `_ASM_RISCV_ASM_H`, `__ASM_STR`, `ASM_INSN_I`, `__REG_SEL`, `REG_L`. In practice this places the file inside the RISC-V instruction encoding and assembler support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_AS_HAS_INSN`, `CONFIG_SMP`, `CONFIG_SHADOW_CALL_STACK`, `CONFIG_KPROBES`, so cross-config architecture builds matter here.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
