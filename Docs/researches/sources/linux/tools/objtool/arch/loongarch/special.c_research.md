# Research: sources/linux/tools/objtool/arch/loongarch/special.c

## Purpose

`special.c` implements LoongArch-specific special-section hooks for alternatives and switch-table discovery. Its main job is to connect dynamic jump instructions to compiler or annotated jump tables so generic objtool branch validation can traverse all switch targets.

## Important APIs and Data Structures

- `arch_support_alt_relocation()` currently rejects architecture support for alternative relocations by returning `false`.
- `arch_find_switch_table()` locates the first relocation for a switch or C jump table associated with an indirect jump.
- `struct table_info` stores instruction offsets and rodata offsets from `.rela.discard.tablejump_annotate`.
- Helpers include `find_reloc_by_table_annotate()`, `get_rodata_table_size_by_table_annotate()`, and `find_reloc_of_rodata_c_jump_table()`.
- `arch_cpu_feature_name()` has no LoongArch feature-name table and returns `NULL`.

## Control Flow

The switch-table path first looks for explicit `.rela.discard.tablejump_annotate` pairs that associate a text instruction with a rodata table. If present, it computes table size by collecting entries for the text section, sorting them by rodata offset, and finding the next distinct table offset. If no annotation exists, it scans the instruction section's relocation section for a relocation referencing `C_JUMP_TABLE_SECTION`.

After finding the table symbol and addend, `arch_find_switch_table()` resolves the table data relocation with `find_reloc_by_dest()` and returns it to the shared jump-table code.

## Dependencies

This file depends on generic special-section structures, list helpers, ELF section and relocation lookup helpers, string matching, and LoongArch `C_JUMP_TABLE_SECTION` naming from `arch/special.h`.

## Integration Points

`check.c` calls `arch_find_switch_table()` while backtracking from `INSN_JUMP_DYNAMIC` instructions. Returned relocations are marked as jump-table starts and expanded into alternative branch targets. The alternative relocation hook is called by generic alternative handling before accepting PC-relative relocations inside replacement code.

## Risks

The table annotation parser assumes relocation pairs and manually advances `reloc`; malformed or odd-length annotation sections can confuse it. The temporary table list is not freed on all paths, which is acceptable for short-lived objtool but still relevant for repeated processing. Sorting and same-offset handling must correctly identify adjacent tables or switch validation can stop too early or consume unrelated entries.

## Test and Build Signals

Signals include successful validation of LoongArch switch statements, correct handling of annotated C jump tables, no false "can't find switch jump table" warnings for supported patterns, and expected rejection of unsupported alternative PC-relative relocations.
