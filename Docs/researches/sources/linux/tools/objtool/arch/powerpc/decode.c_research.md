# Research: sources/linux/tools/objtool/arch/powerpc/decode.c

## Purpose

`decode.c` supplies the minimal PowerPC objtool architecture hooks. It decodes branch instructions enough for control-flow analysis, defines PowerPC CFI initialization, names CFI registers, and maps relocation sizing and ftrace matching.

## Important APIs and Data Structures

- `arch_decode_instruction()` reads a 32-bit instruction, byte-swaps if needed, and classifies branch opcode 18 forms.
- `arch_jump_destination()` converts relative or absolute branch immediates into section offsets.
- `arch_initial_func_cfi_state()` initializes CFA at SP and return address at CFA offset zero.
- `arch_reg_name[]` names `r0` through `r31` plus `ra`.
- `arch_reloc_size()` returns 4-byte sizes for common PowerPC 32-bit relocation records and 8 otherwise.
- Several hooks (`arch_decode_hint_reg()`, `arch_nop_insn()`, `arch_ret_insn()`) currently abort with `exit(-1)`.

## Control Flow

The decoder reads the instruction, extracts opcode bits, defaults to `INSN_OTHER`, and only handles opcode 18 branch forms. A `bl .+4` self-call pattern is ignored as ordinary code. Link-bit branches become `INSN_CALL`; non-link branches become `INSN_JUMP_UNCONDITIONAL`. Absolute-address branches preserve the AA flag in the immediate for later destination calculation. Opcode 1 is treated as an 8-byte instruction; other instructions are 4 bytes.

## Dependencies

This file depends on generic objtool architecture, ELF, warning, disassembly, and builtin option headers. It relies on `bswap_if_needed()` for target endianness and PowerPC relocation constants from the architecture ELF headers.

## Integration Points

`check.c` uses this decoder when walking PowerPC text sections and resolving branch destinations. `arch_initial_func_cfi_state()` seeds shared stack validation and ORC-like CFI state, though this subset does not include a PowerPC ORC implementation. `arch_disas_info_init()` integrates with `disas.c` when built with disassembly support.

## Risks

The decoder recognizes only a narrow branch subset, so stack validation or advanced control-flow checks are limited. Unsupported hooks abort rather than returning graceful errors, making option combinations that require NOP/RET emission or unwind hint decoding unsafe for PowerPC. Branch immediate handling stores the AA flag in the immediate, so all users must preserve the `arch_jump_destination()` convention.

## Test and Build Signals

Build signals include successful PowerPC objtool compilation with BFD disassembly support when enabled. Behavioral signals include correct `_mcount` recognition, correct branch target resolution for relative and absolute branches, no endian regressions on big-endian objects, and avoidance of unsupported objtool actions that would hit the `exit(-1)` hooks.
