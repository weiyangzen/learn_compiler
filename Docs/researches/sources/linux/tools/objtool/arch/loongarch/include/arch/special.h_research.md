# Research: sources/linux/tools/objtool/arch/loongarch/include/arch/special.h

## Purpose

`special.h` defines LoongArch entry sizes and field offsets for special objtool sections, including exception tables, jump labels, and alternatives. Shared special-section parsing code uses these constants to decode architecture-specific binary layouts.

## Important APIs and Data Structures

- `EX_ENTRY_SIZE`, `EX_ORIG_OFFSET`, and `EX_NEW_OFFSET` describe exception table records.
- `JUMP_ENTRY_SIZE`, `JUMP_ORIG_OFFSET`, `JUMP_NEW_OFFSET`, and `JUMP_KEY_OFFSET` describe jump-label records.
- `ALT_ENTRY_SIZE`, `ALT_ORIG_OFFSET`, `ALT_NEW_OFFSET`, `ALT_FEATURE_OFFSET`, `ALT_ORIG_LEN_OFFSET`, and `ALT_NEW_LEN_OFFSET` describe alternatives.
- `C_JUMP_TABLE_SECTION` names the annotated C jump-table section used by LoongArch switch-table lookup.

## Control Flow

This header has no direct control flow. Its constants parameterize parsing in generic special-section code and architecture switch-table logic.

## Dependencies

The definitions must match LoongArch kernel assembly macros that emit `__ex_table`, `__jump_table`, and `.altinstructions` entries. `arch/loongarch/special.c` also relies on `C_JUMP_TABLE_SECTION` for C jump-table recognition.

## Integration Points

`special_get_alts()` uses the record sizes and offsets to create `struct special_alt` objects consumed by `check.c`. LoongArch `arch_find_switch_table()` uses the C jump-table section name to recognize tables that have symbol-backed entries rather than anonymous compiler switch tables.

## Risks

Offset drift between this header and kernel-emitted metadata would corrupt alternative and exception-table resolution. A wrong `JUMP_KEY_OFFSET` can break jump-label classification. A wrong C jump-table section name prevents objtool from discovering annotated indirect jump destinations.

## Test and Build Signals

Build signals include successful parsing of LoongArch special sections. Behavioral signals include alternatives showing correct original/replacement lengths, exception-table alternatives attached to the right instruction, jump-label stats that match expected NOP/JMP sites, and no "special: can't find orig instruction" diagnostics.
