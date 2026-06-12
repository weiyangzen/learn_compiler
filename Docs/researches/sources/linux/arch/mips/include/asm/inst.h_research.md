# Research: sources/linux/arch/mips/include/asm/inst.h

## Purpose
Format of an instruction in memory. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Key structs include `struct mm_decoded_insn`. Typedef aliases include `mips_instruction`. The macro surface is anchored by `I_OPCODE_SFT`, `MIPSInst_OPCODE`, `I_JTARGET_SFT`, `MIPSInst_JTARGET`, `I_RS_SFT`, `MIPSInst_RS`, `I_RT_SFT`, `MIPSInst_RT`, `I_IMM_SFT`, `MIPSInst_SIMM`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `I_OPCODE_SFT`, `MIPSInst_OPCODE`, `I_JTARGET_SFT`, `MIPSInst_JTARGET`, `I_RS_SFT`, `MIPSInst_RS`, `I_RT_SFT`, `MIPSInst_RT`.

## Dependencies
Direct dependencies are `uapi/asm/inst.h`.

## Integration Points
Trap handlers, signal paths, ptrace, and instruction emulation depend on this header for architectural decoding and state layout.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 88 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family.
