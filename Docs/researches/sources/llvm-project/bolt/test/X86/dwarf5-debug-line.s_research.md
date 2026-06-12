# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-line.s

## Purpose

This test checks that BOLT preserves and rewrites a DWARF5 `.debug_line` table correctly, including line-string references and MD5 file checksums.

## Important APIs/Data Structures

- DWARF5 `.debug_info` uses `DW_FORM_strx1`, `.debug_str_offsets`, `DW_FORM_addrx`, `DW_AT_addr_base`, and `.debug_addr`.
- The line table uses file index 0 with include directory `"."`, file name `"main.cpp"`, and MD5 checksum `bb12fec8d002b1f0e06f7dee4604c6cc`.
- `llvm-dwarfdump --show-form --verbose --debug-line` validates the decoded line-table header.
- `llvm-bolt --update-debug-sections` performs the rewrite being tested.

## Control Flow

The assembly emits a minimal `main` function with DWARF5 compile-unit metadata and a DWARF5 line table generated from `.file 0 "." "main.cpp" md5 ...`. The precheck confirms the original line table has exactly one file entry at index 0 with the expected directory and checksum. After BOLT, the postcheck verifies the same version, directory, file name, checksum, and absence of an unexpected second file entry.

## Dependencies

The test depends on Linux, DWARF5 line-table support, x86_64 ELF assembly, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points

This file integrates with BOLT's DWARF5 line-table reader/writer and string-offset handling. It verifies that BOLT does not accidentally downgrade, duplicate, or corrupt file-table metadata while updating debug sections.

## Risks

DWARF5 file numbering differs from older line tables, so off-by-one handling could create or check the wrong file entry. The test is also sensitive to `llvm-dwarfdump` formatting for `.debug_line_str` references and checksum display.

## Test/Build Signals

Both pre- and post-BOLT dumps must show `version: 5`, include directory entry 0 resolving to `"."`, file entry 0 resolving to `"main.cpp"`, the expected MD5 checksum, and no `file_names[  1]` entry.
