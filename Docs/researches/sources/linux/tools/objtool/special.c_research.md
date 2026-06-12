# Research: sources/linux/tools/objtool/special.c

## Purpose
Parses architecture-defined special sections that represent runtime-patched or redirected instruction flows, producing `special_alt` records for objtool analysis.

## Important APIs/Data Structures
- `struct special_entry` describes section name, entry size, field offsets, grouping, jump/nop behavior, feature offset, and key offset.
- `entries[]` covers `.altinstructions`, `__jump_table`, and `__ex_table`.
- `arch_handle_alternative()` is a weak hook for architecture adjustment.
- `get_alt_entry()` extracts one entry's relocations and metadata.
- `special_get_alts()` builds a list of parsed alternatives.

## Control Flow
For each configured special section, `special_get_alts()` verifies section size, allocates one `special_alt` per entry, and calls `get_alt_entry()`. That function reads lengths/features, resolves original and replacement relocations to section offsets, applies architecture handling, and captures jump-label key addends.

## Dependencies
Depends on architecture special offsets/sizes from `arch/special.h`, objtool ELF lookup helpers, builtin options, and warning macros.

## Integration Points
Feeds objtool's checker with alternative, jump-label, and exception-table edges so static validation models runtime control-flow changes.

## Risks
Missing relocation entries are fatal because offsets cannot be trusted without them. The exception-table offset hack for `_ASM_EXTABLE_EX` is architecture-specific and could be fragile if encoding changes.

## Test/Build Signals
Objtool should parse special sections without `size not a multiple` or `can't find ... reloc` errors. Architecture builds with alternatives and jump labels exercise this path.
