# Research: sources/linux/tools/objtool/arch/x86/decode.c

## Purpose

`decode.c` implements x86 objtool instruction decoding and architecture hooks. It converts x86 instruction bytes into generic objtool instruction types, extracts stack operations for CFI validation, handles relocation addend conventions, and identifies x86-specific thunk and instrumentation symbols.

## Important APIs and Data Structures

- `arch_decode_instruction()` uses the kernel x86 instruction decoder to fill `struct instruction`.
- `arch_reg_name[]` names CFI registers from `rax` through `r15` plus return address.
- Stack operation emission uses `struct stack_op` with register, memory, push/pop, add, and and-source forms.
- `arch_adjusted_addend()` and `arch_insn_adjusted_addend()` normalize PC-relative and physical-address-style relocation addends.
- `arch_decode_hint_reg()` maps ORC hint registers to CFI bases.
- `arch_is_retpoline()`, `arch_is_rethunk()`, and `arch_is_embedded_insn()` classify x86 thunk symbols.
- `arch_nop_insn()`, `arch_ret_insn()`, `arch_reloc_size()`, and `arch_absolute_reloc()` support patching and relocation logic.

## Control Flow

The decoder detects 32-bit versus 64-bit mode from the ELF machine type, decodes prefixes/opcodes/ModRM/SIB, initializes the instruction as `INSN_OTHER`, then switches on opcode bytes. It classifies direct and conditional jumps, direct and indirect calls, returns, syscall/sysret, traps, BUG instructions, ENDBR, CLAC/STAC, CLD/STD, RIP-relative LEA, and NOP variants.

For stack validation, it emits operations for pushes, pops, CALL return-address pushes, `leave`, SP arithmetic, frame-pointer moves, stack stores/loads, stack realignment, and selected memory pop forms. Noinstr-specific handling also detects early `.init.text` pv_ops setup and records pv_ops targets.

## Dependencies

This file embeds the kernel x86 instruction decoder sources, includes x86 NOP and ORC definitions, uses generic objtool architecture/check/ELF/warning APIs, and depends on x86 relocation constants from `arch/elf.h`.

## Integration Points

`check.c` calls the decoder for every text instruction and consumes the generated instruction types and stack operations for branch validation, CFI propagation, retpoline/rethunk checks, IBT validation, SLS validation, and ORC generation. `elf.c` and jump/call resolution rely on the adjusted-addend helpers. `disas.c` gets BFD setup from `arch_disas_info_init()`.

## Risks

The decoder intentionally recognizes only stack-relevant forms and validator-relevant control-flow forms; missing a compiler-emitted prologue pattern can cause false stack warnings. ModRM/SIB filtering avoids complex addressing, so new stack patterns may need explicit support. PC-relative addend math is sensitive to instruction length and relocation offset. Noinstr pv_ops detection is tied to exact instruction lengths and `.init.text` patterns.

## Test and Build Signals

Signals include successful x86 objtool builds with embedded decoder sources, correct recognition of `__fentry__`, valid stack validation for compiler prologues/epilogues, generated retpoline/return/static-call/ORC metadata with correct relocations, IBT and SLS warnings only on real violations, and disassembly support selecting `bfd_arch_i386` with AT&T syntax.
