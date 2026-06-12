# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-info-dwarf4-debug-line.s

## Purpose

This test checks that BOLT can update an executable whose `.debug_info` is DWARF5 while its `.debug_line` contribution remains DWARF4.

## Important APIs/Data Structures

- `.debug_info` contains a DWARF5 compile unit with unit type, address size, `DW_AT_stmt_list`, and address range attributes.
- `.debug_line` is emitted from `.file` and `.loc` directives under `llvm-mc -dwarf-version=4`.
- `llvm-dwarfdump --debug-line` validates line-table version and file-name metadata.
- `llvm-bolt --update-debug-sections` rewrites the debug sections across mixed DWARF versions.

## Control Flow

The assembly describes a minimal `main` function and manually emits DWARF5 `.debug_info` plus abbreviations and strings, while the assembler-generated line table is DWARF4. The test assembles with `-dwarf-version=4`, links with `-dwarf-5`, runs BOLT, and checks both original and bolted line tables for version 4 and stable `main.cpp` file metadata.

## Dependencies

The test depends on Linux, mixed-version DWARF handling, x86_64 ELF assembly, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points

This file targets BOLT's line-table parser and writer when CU metadata and line program versions differ. It ensures BOLT keys line-table processing off the line table's own version rather than assuming the compile unit's DWARF version.

## Risks

Mixed DWARF versions can lead to mis-parsing file-name records, directory indices, or line table headers. If BOLT rewrites the line table as DWARF5 or changes legacy fields, consumers expecting DWARF4 line metadata could break.

## Test/Build Signals

Both pre- and post-BOLT `llvm-dwarfdump --debug-line` output must show `version: 4` and `file_names[  1]` for `"main.cpp"` with directory index, modification time, and length fields preserved at zero.
