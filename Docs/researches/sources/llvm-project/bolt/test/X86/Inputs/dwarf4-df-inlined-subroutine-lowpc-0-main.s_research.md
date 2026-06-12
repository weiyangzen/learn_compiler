# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-inlined-subroutine-lowpc-0-main.s

## Purpose

This file is an X86 assembly fixture for BOLT DWARF4 split-DWARF handling. It models two always-inlined helper functions, `doStuff` and `doStuffSame`, plus `main`, and the top comment states that the assembly was manually modified so `DW_TAG_inlined_subroutine` entries use `DW_AT_low_pc` equal to zero. The fixture is aimed at BOLT paths that must distinguish a valid address-table index zero or low-PC value from a missing address.

## Important APIs/Data Structures

The executable-facing symbols are `_Z7doStuffi`, `_Z11doStuffSamei`, and `main`. The debug data is encoded through `.debug_info`, `.debug_info.dwo`, `.debug_abbrev`, `.debug_abbrev.dwo`, `.debug_ranges`, `.debug_addr`, `.debug_gnu_pubnames`, and `.debug_gnu_pubtypes`. The key DWARF records are the skeleton compile unit with `DW_AT_low_pc` set to zero, a CU `DW_AT_ranges` list spanning all three functions, DWO subprogram DIEs, abstract-origin DIEs for inline functions, and inlined-subroutine DIEs with low-PC forms that exercise zero-valued address references.

## Control Flow

`doStuff` and `doStuffSame` each save the incoming integer, conditionally increment it, and return it. `main` copies `argc` into stack slots, executes both helper bodies inline, and returns their sum. The line table labels `.Ltmp*` map these code ranges back to the original inlined source lines.

## Dependencies

The fixture depends on the assembler accepting GNU-style DWARF directives, COMDAT-free function sections, CFI directives, `.debug_*` sections, and DWO GNU extensions such as `DW_AT_GNU_dwo_name`, `DW_AT_GNU_dwo_id`, `DW_FORM_GNU_str_index`, and `DW_FORM_GNU_addr_index`.

## Integration Points

BOLT tests can assemble and link this input to check that DWARF rewriting preserves inlined-subroutine address semantics when low PC is zero. The `.debug_addr` table bridges DWO address indexes to concrete function labels, and pubnames/pubtypes give debugger index consumers searchable public entries.

## Risks

The fixture is sensitive to label arithmetic and abbreviation layout. Treating low PC zero as absent would drop inline ranges or attach them to the wrong function. Reordering `.debug_addr` entries or changing the DWO ID without updating references would make split-DWARF resolution fail.

## Test/Build Signals

Successful assembly should produce an object with three functions, skeleton/DWO debug sections, a range list covering all function bodies, and GNU pubnames/pubtypes. Debug dumps should show the inlined subroutine DIEs retaining zero low-PC encoding instead of being discarded.
