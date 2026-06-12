# Research: sources/linux/arch/riscv/include/asm/insn-def.h

## Purpose
This header provides instruction encoding and assembler support for the RISC-V Linux port, with its visible interface centered on `__ASM_INSN_DEF_H`, `INSN_R_FUNC7_SHIFT`, `INSN_R_RS2_SHIFT`, `INSN_R_RS1_SHIFT`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Notable macros/constants: `__ASM_INSN_DEF_H`, `INSN_R_FUNC7_SHIFT`, `INSN_R_RS2_SHIFT`, `INSN_R_RS1_SHIFT`, `INSN_R_FUNC3_SHIFT`, `INSN_R_RD_SHIFT`, `INSN_R_OPCODE_SHIFT`, `INSN_I_SIMM12_SHIFT`, `INSN_I_RS1_SHIFT`, `INSN_I_FUNC3_SHIFT`, `INSN_I_RD_SHIFT`, `INSN_I_OPCODE_SHIFT`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  __ASM_INSN_DEF_H, ifdef  __ASSEMBLER__, ifdef  CONFIG_AS_HAS_INSN, ifdef  CONFIG_AS_HAS_INSN, ifdef  CONFIG_64BIT, ifdef  CONFIG_64BIT.

## Dependencies
- Direct includes: `asm/asm.h`, `asm/gpr-num.h`, `linux/stringify.h`.
- Important build-time gates: `CONFIG_AS_HAS_INSN`, `CONFIG_64BIT`.

## Integration Points
Integration happens through neighbor headers such as `asm/asm.h`, `asm/gpr-num.h`, `linux/stringify.h`; macro-based inclusion sites using `__ASM_INSN_DEF_H`, `INSN_R_FUNC7_SHIFT`, `INSN_R_RS2_SHIFT`, `INSN_R_RS1_SHIFT`, `INSN_R_FUNC3_SHIFT`. In practice this places the file inside the RISC-V instruction encoding and assembler support layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_AS_HAS_INSN`, `CONFIG_64BIT`, so cross-config architecture builds matter here.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
