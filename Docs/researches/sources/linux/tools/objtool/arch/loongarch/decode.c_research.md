# Research: sources/linux/tools/objtool/arch/loongarch/decode.c

## Purpose

`decode.c` implements the LoongArch side of objtool's architecture contract. It identifies LoongArch instructions, maps branch/call/return/trap forms into generic `enum insn_type` values, emits stack operations for CFI tracking, and supplies relocation, ftrace, NOP/RET, and initial-CFI helpers used by the shared objtool checker.

## Important APIs and Data Structures

- `arch_decode_instruction()` decodes one fixed-width `LOONGARCH_INSN_SIZE` instruction into `struct instruction`.
- `arch_reg_name[]` names the LoongArch CFI register indexes.
- `arch_ftrace_match()`, `arch_jump_destination()`, `arch_insn_adjusted_addend()`, `arch_pc_relative_reloc()`, `arch_reloc_size()`, and `arch_jump_table_sym_offset()` provide common arch hooks.
- `arch_callee_saved_reg()` marks RA, FP, and S registers as callee-saved.
- `arch_decode_hint_reg()` translates ORC hint registers to CFI bases.
- Stack effects are emitted as `struct stack_op` entries with `OP_SRC_*` and `OP_DEST_*` values.
- Decoder helpers cover LoongArch instruction formats: `reg0i26`, `reg1i21`, `reg2i12`, `reg2i14`, `reg2i16`, and `reg3`.

## Control Flow

`arch_decode_instruction()` first validates `EM_LOONGARCH`, rejects short buffers, initializes the generic instruction fields, then interprets the 32-bit instruction through `union loongarch_instruction`. Format-specific helpers classify unconditional branches, calls, conditional branches, JIRL returns/dynamic calls/dynamic jumps, traps, BUG markers, NOPs, and ERTN returns.

Stack-affecting `addi.d`, `ld.d`, `st.d`, `ldptr.d`, and `stptr.d` patterns add stack operations for the shared CFI engine. `addi.d fp,sp,imm` and `addi.d sp,fp,imm` also cooperate with function frame-pointer tracking by setting `func->frame_pointer`.

## Dependencies

This file depends on Linux LoongArch instruction definitions from `asm/inst.h`, ORC constants from `asm/orc_types.h`, generic objtool instruction and CFI types from `objtool/check.h` and `objtool/arch.h`, relocation constants from `arch/elf.h`, and warning/disassembly helpers.

## Integration Points

The shared decoder pass in `check.c` calls `arch_decode_instruction()` for each text instruction. Branch destination and relocation helpers feed jump, call, and jump-table resolution. Generated stack operations feed `update_cfi_state()` in `check.c`. ORC unwind hint decoding and ORC emission depend on the CFI register mapping. `arch_nop_insn()` and `arch_ret_insn()` support objtool patching paths that need architecture-valid replacement bytes.

## Risks

Immediate sign-extension and branch destination math must match LoongArch encoding rules; a wrong shift or sign bit can send control-flow validation to the wrong target. The fixed-width cast from section bytes assumes aligned, available instruction data after the max-length check. The `stptr.d ra,sp,0` special case intentionally avoids treating that pattern as a normal save, so changes could affect unwind state. Frame-pointer detection depends on `find_func_containing()` and can silently skip if symbol boundaries are missing.

## Test and Build Signals

Build signals include successful objtool compilation for LoongArch with `asm/inst.h` opcode names and relocation constants available. Behavioral signals include correct recognition of `_mcount`, valid ORC generation from LoongArch stack operations, no unexpected ELF-machine errors for LoongArch objects, stable switch/jump-table handling for PC-relative LoongArch relocations, and valid NOP/RET patch bytes for 4-byte instruction slots.
