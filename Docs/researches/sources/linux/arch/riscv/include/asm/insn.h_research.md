# Research: sources/linux/arch/riscv/include/asm/insn.h

## Purpose
This header provides instruction encoding and assembler support for the RISC-V Linux port, with its visible interface centered on `riscv_insn_is_system`, `riscv_insn_is_branch`, `riscv_insn_is_c_jr`, `riscv_insn_is_c_jalr`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `riscv_insn_is_system`, `riscv_insn_is_branch`, `riscv_insn_is_c_jr`, `riscv_insn_is_c_jalr`, `riscv_insn_extract_jtype_imm`, `riscv_insn_insert_jtype_imm`, `riscv_insn_extract_utype_itype_imm`, `riscv_insn_insert_utype_itype_imm`.
- Notable macros/constants: `_ASM_RISCV_INSN_H`, `RV_INSN_FUNCT3_MASK`, `RV_INSN_FUNCT3_OPOFF`, `RV_INSN_OPCODE_MASK`, `RV_INSN_OPCODE_OPOFF`, `RV_INSN_FUNCT12_OPOFF`, `RV_ENCODE_FUNCT3`, `RV_ENCODE_FUNCT12`, `RV_I_IMM_SIGN_OPOFF`, `RV_I_IMM_11_0_OPOFF`, `RV_I_IMM_SIGN_OFF`, `RV_I_IMM_11_0_OFF`.

## Control Flow
This file exposes behavior through helpers such as `riscv_insn_is_system`, `riscv_insn_is_branch`, `riscv_insn_is_c_jr`, `riscv_insn_is_c_jalr`, `riscv_insn_extract_jtype_imm`, `riscv_insn_insert_jtype_imm`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_INSN_H, if  __riscv_xlen == 32, if  defined(CONFIG_64BIT).

## Dependencies
- Direct includes: `linux/bits.h`.
- Important build-time gates: `CONFIG_64BIT`.

## Integration Points
Integration happens through callers of `riscv_insn_is_system`, `riscv_insn_is_branch`, `riscv_insn_is_c_jr`, `riscv_insn_is_c_jalr`, `riscv_insn_extract_jtype_imm`; neighbor headers such as `linux/bits.h`. In practice this places the file inside the RISC-V instruction encoding and assembler support layer.

## Risks
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_64BIT`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `riscv_insn_is_system`, `riscv_insn_is_branch`, `riscv_insn_is_c_jr`, `riscv_insn_is_c_jalr`, `riscv_insn_extract_jtype_imm`, `riscv_insn_insert_jtype_imm`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
