# Research: sources/linux/tools/objtool/arch/powerpc/include/arch/special.h

## Purpose

`special.h` defines PowerPC record sizes and offsets for objtool's special-section parser. It describes exception-table, jump-label, and alternative-entry layouts for PowerPC objects.

## Important APIs and Data Structures

- Exception entries are 8 bytes with original and new offsets at 0 and 4.
- Jump entries are 16 bytes with original, new, and key fields at offsets 0, 4, and 8.
- Alternative entries are 12 bytes with original, replacement, feature, original length, and new length fields.

## Control Flow

The header has no executable control flow. Its constants direct generic parsing of binary metadata sections into `struct special_alt` records.

## Dependencies

The offsets must match PowerPC kernel macros that emit `__ex_table`, `__jump_table`, and `.altinstructions` contents. The definitions are consumed by objtool special-section code outside this file.

## Integration Points

`check.c` obtains parsed alternatives through `special_get_alts()` and then validates branch/CFI paths across them. PowerPC-specific `special.c` currently does not implement the runtime hooks needed for switch-table or alternative relocation support, so these layout constants are the primary PowerPC special-section contribution in this subset.

## Risks

Mismatched sizes or offsets can attach alternatives to the wrong instruction or corrupt jump-label interpretation. Since PowerPC special hooks abort for some operations, enabling special-section validation without completing those hooks can fail hard.

## Test and Build Signals

Signals include successful parsing of PowerPC special sections and absence of "special: can't find orig instruction" diagnostics for objects with exception tables, jump labels, or alternatives.
