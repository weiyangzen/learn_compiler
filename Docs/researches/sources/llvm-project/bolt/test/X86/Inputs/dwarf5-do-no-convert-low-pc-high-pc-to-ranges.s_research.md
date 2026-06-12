# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-do-no-convert-low-pc-high-pc-to-ranges.s

## Purpose
This assembly input models a small optimized C++ program with DWARF v5 debug info whose compile unit and subprograms are described with `DW_AT_low_pc`/`DW_AT_high_pc`, not a range list. Its name indicates the regression target: consumers or rewriters should not eagerly convert low/high PC pairs to `DW_AT_ranges` when rewriting the unit.

## Important APIs/Data Structures
The executable surface is a single `main` symbol plus an external weak declaration `_Z13may_not_existv`. The debug surface includes `.debug_loclists` with three offset-pair lists, `.debug_abbrev` entries for `DW_TAG_compile_unit`, `DW_TAG_subprogram`, `DW_TAG_formal_parameter`, `DW_TAG_variable`, `DW_TAG_inlined_subroutine`, and `DW_TAG_call_site`, and `.debug_info` version 5 using `DW_FORM_addrx`, `DW_FORM_loclistx`, `DW_FORM_ref4`, and `DW_FORM_data4`. `.debug_addr`, `.debug_str_offsets`, `.debug_str`, and `.debug_line` provide indexed addresses, strings, and line table data.

## Control Flow
`main` saves `%rbx`, copies `argc`, checks `_Z13may_not_existv@GOTPCREL(%rip)`, conditionally calls `_Z13may_not_existv@PLT`, increments the saved argument as the inlined `helper`, returns it in `%eax`, and restores `%rbx`. The debug info mirrors this with abstract `helper`, concrete `main`, an inlined-subroutine DIE for the helper body, and a call-site DIE for the weak call.

## Dependencies
The file depends on the assembler supporting x86-64 ELF syntax, CFI directives, DWARF v5 sections, and indexed forms. Runtime linkage may leave `_Z13may_not_existv` unresolved as a weak external. Debug relocations depend on local labels such as `.Lfunc_begin0`, `.Ltmp*`, `.Ldebug_loc*`, `.Laddr_table_base0`, and `.Lline_table_start0`.

## Integration Points
This input integrates with BOLT-style tests that assemble the file, run binary rewriting, and inspect emitted DWARF. The sensitive integration points are the CU/subprogram low/high PC attributes, location-list base handling, address table indexes, and inlined-subroutine coverage.

## Risks
The primary risk is a debug-info rewriter normalizing PC coverage into range lists and changing the intended low/high PC representation. Other risks include incorrect relocation of `DW_FORM_addrx` indexes, stale `.debug_loclists` offsets after layout changes, and losing the weak-call call-site DIE.

## Test/Build Signals
The source has no inline `RUN` or `CHECK` lines; it is an input artifact for another test. Build health is signaled by successful assembly of the DWARF v5 sections and by post-rewrite inspection showing `DW_AT_low_pc`/`DW_AT_high_pc` retained where present, valid `.debug_addr` indexes, and intact `.debug_loclists` entries for `argc`, `argv`, and `j`.
