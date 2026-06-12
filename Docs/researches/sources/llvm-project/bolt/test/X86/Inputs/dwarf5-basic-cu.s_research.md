# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-basic-cu.s

## Purpose
This file is a minimal DWARF v5 compile-unit fixture for a simple `main()` returning zero. It establishes baseline BOLT behavior for DWARF5 `.debug_info`, `.debug_str_offsets`, and `.debug_addr` without type units or split DWARF.

## Important APIs/Data Structures
The executable symbol is `main`. The debug structures are one DWARF5 `DW_TAG_compile_unit`, one `DW_TAG_subprogram`, one `DW_TAG_base_type` for `int`, a `.debug_str_offsets` contribution with `.Lstr_offsets_base0`, a `.debug_addr` contribution with `.Laddr_table_base0`, and a line table.

## Control Flow
Runtime control flow is a standard frame setup, zero return value, frame teardown, and `retq`. Debug-info flow maps indexed low-PC attributes through address table entry zero and resolves producer, source name, compilation directory, function name, and type name through the string-offset table.

## Dependencies
The fixture depends on DWARF v5 unit headers, `DW_AT_str_offsets_base`, `DW_AT_addr_base`, indexed address forms, indexed string forms, and assembler support for `.debug_str_offsets` and `.debug_addr`. The comment records generation with `-gdwarf-5`, `-gno-pubnames`, and `-fdebug-types-section`.

## Integration Points
BOLT can use this input as a smoke test for DWARF5 CU rewriting before harder fixtures involving calls, type units, or split data. It integrates with address-table relocation, string-offset preservation, and line-table consistency for a single function.

## Risks
A DWARF4-oriented path may misread the v5 unit header or indexed forms. Because the test is minimal, it may pass even if more complex DWARF5 features are broken, so it should be treated as a baseline rather than comprehensive coverage. Address table entry zero is critical because both CU and subprogram low PCs use it.

## Test/Build Signals
Signals are successful assembly and `llvm-dwarfdump --debug-info --debug-addr --debug-str-offsets` showing a valid DWARF5 CU and address table. After BOLT, `main` should still resolve through the indexed address and retain valid source line information.
