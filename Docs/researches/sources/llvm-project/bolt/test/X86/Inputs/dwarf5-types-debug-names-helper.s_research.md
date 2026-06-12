# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-types-debug-names-helper.s

## Purpose
This helper fixture tests DWARF5 `.debug_names` handling when a file contains both a type unit and a compile unit. It defines `_Z3foov` and publishes names for a shared `Foo2a` type, base types, and the function through the DWARF5 accelerator table.

## Important APIs/Data Structures
The runtime API is `_Z3foov`. The debug data starts with a COMDAT `.debug_info` type unit keyed by the type signature `1175092228111723119`, followed by a normal compile unit. `.debug_names` is the key data structure: it has CU and local type-unit counts, buckets, hashes, name strings, abbreviation records, and name entries using `DW_IDX_die_offset` and `DW_IDX_type_unit`. The fixture also uses `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `.debug_abbrev`, and `.debug_line`.

## Control Flow
Runtime control flow is a minimal function frame and return. Debug lookup flow starts in `.debug_names`, maps a queried name to a bucket/hash entry, resolves whether the entry belongs to the CU or the local type unit, then follows the DIE offset into `.debug_info`. That lookup flow is the behavior BOLT must preserve.

## Dependencies
The fixture depends on DWARF5 `.debug_names` layout, type-unit signatures, COMDAT section grouping, x86-64 ELF, and C++ name mangling. It also depends on the same type signature being used by related main/helper fixtures to test type deduplication behavior.

## Integration Points
BOLT integration is through debug accelerator table maintenance. If BOLT rewrites `.debug_info` or moves/merges type units, `.debug_names` CU/type-unit indexes and DIE offsets must stay valid. This helper complements a main fixture that has similar type-unit metadata.

## Risks
`.debug_names` is especially offset-sensitive: bucket counts, hashes, abbreviation layout, local type-unit indexes, and DIE offsets are all hand encoded. Changing a DIE size or name order without recalculating the table can break accelerator lookup while leaving the object assembleable.

## Test/Build Signals
The fixture should assemble with `_Z3foov`, a COMDAT type-unit `.debug_info` contribution, a normal CU, and `.debug_names`. A useful validation signal is `llvm-dwarfdump --debug-names` or equivalent output resolving `foo`, `Foo2a`, `int`, and `char` entries to expected CU/type-unit DIEs after BOLT processing.
