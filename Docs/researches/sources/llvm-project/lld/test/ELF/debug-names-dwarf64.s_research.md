# Research: sources/llvm-project/lld/test/ELF/debug-names-dwarf64.s

## Purpose
Validates `.debug_names` generation/merging for DWARF64 compilation units and 64-bit offsets.
It protects the name-index path from assuming DWARF32 unit headers and four-byte contribution lengths.

## Important APIs/Data Structures
Uses DWARF64 `.debug_info`, `.debug_abbrev`, string/line/addr sections, `.debug_names` headers, and `DW_IDX_compile_unit`/`DW_IDX_die_offset` entries.
The fixture includes explicit DWARF64 unit length encodings, 64-bit offsets, and name entries that must be remapped into the final linked debug sections.

## Control Flow
The object is assembled and linked with `--debug-names`; `llvm-dwarfdump` checks that generated name-index headers and entries use correct DWARF64-aware offsets and formats.
The FileCheck patterns focus on header format, CU offset list, abbreviation table, and entries for the generated C++ symbols/types in the fixture.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
Covers lld's DWARF64 parsing and name-index writer, including offset-size transitions from DWARF32 assumptions.
This integrates with debug info relocation because the output name index must point at final DIE offsets after lld lays out `.debug_info`.

## Risks
Using 32-bit offset math for DWARF64 can truncate CU offsets, corrupt buckets, or associate names with wrong DIEs.
Such failures may not affect program execution, but they make debugger accelerator lookup unreliable or impossible for large DWARF64 objects.

## Test/Build Signals
The FileCheck expectations in the source match DWARF64 format/header fields, CU offsets, and name entries.
A passing run means `llvm-dwarfdump` can parse the resulting `.debug_names` and observe the expected DWARF64 format and remapped offsets.
