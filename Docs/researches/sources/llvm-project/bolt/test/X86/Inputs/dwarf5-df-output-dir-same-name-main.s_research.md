# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-output-dir-same-name-main.s

## Purpose

This split-DWARF main fixture is the companion to the same-basename DWO output-directory test. It defines a trivial `main()` and was manually modified so `DW_AT_dwo_name` uses the partial path `objects/o1/split.dwo`.

## Important APIs/Data Structures

- Text symbol `main` implements `int main() { return 0; }`.
- `.debug_info` contains the skeleton unit with `DW_AT_stmt_list`, `DW_AT_str_offsets_base`, `DW_AT_comp_dir`, `DW_AT_dwo_name`, `DW_AT_low_pc`, `DW_AT_high_pc`, and `DW_AT_addr_base`.
- `.debug_str` and `.debug_str.dwo` contain `objects/o1/split.dwo`, the manually edited DWO path.
- `.debug_info.dwo` contains a full compile unit with `main` as a `DW_TAG_subprogram` and `int` as a base type.
- `.debug_addr`, `.debug_gnu_pubnames`, `.debug_gnu_pubtypes`, and `.debug_line` complete the split-DWARF fixture.

## Control Flow

The machine code initializes a stack slot, zeroes `%eax`, restores the frame pointer, and returns. The meaningful flow for the test is debug-output naming: the object's skeleton and DWO string tables initially point at `objects/o1/split.dwo`, and BOLT must rewrite that to a unique DWO filename in the output directory.

## Dependencies

The file depends on DWARF v5 split-DWARF forms, x86-64 ELF assembly, LLVM MC's `-split-dwarf-file` handling, and BOLT's output-path logic. It is linked with the helper object whose DWO basename is also `split.dwo`.

## Integration Points

`dwarf5-df-output-dir-same-name.test` uses this file as the main executable entry point and pairs it with `dwarf5-df-output-dir-same-name-helper.s`. It exercises BOLT's skeleton CU string rewriting, DWO emission, output-directory creation, and collision-free naming across multiple CUs.

## Risks

Because both CUs intentionally share the basename `split.dwo`, incorrect path canonicalization or basename-only indexing can overwrite one rewritten DWO or point both skeleton units at the same output file. The manually edited strings also mean the `.debug_str_offsets` contributions must stay in sync with string table contents.

## Test/Build Signals

The test signal is a successful `llvm-bolt --update-debug-sections --dwarf-output-path=...` run followed by directory listing and `llvm-dwarfdump --debug-info` output showing two distinct DWO files and skeleton `DW_AT_dwo_name` values such as `split.dwo0.dwo` and `split.dwo1.dwo`.
