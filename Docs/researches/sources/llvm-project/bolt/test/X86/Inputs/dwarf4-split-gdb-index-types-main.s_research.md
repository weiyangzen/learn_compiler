# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-split-gdb-index-types-main.s

## Purpose
This file is an x86-64 assembly fixture for a BOLT DWARF test that combines DWARF v4 split-DWARF skeleton/debug information, type units, and GNU public-name/public-type index sections. The source model is a small `main` using two C++ structures, so the generated debug payload can exercise type signatures and `.dwo` references without relying on complex executable behavior.

## Important APIs/Data Structures
The executable API is only the `main` symbol. The important data structures are encoded DWARF records: skeleton `DW_TAG_compile_unit` in `.debug_info`, split compile-unit and type-unit DIEs in `.debug_info.dwo` and `.debug_types.dwo`, two structure type units with signatures `7448148824980338162` and `5322170643381124694`, and declaration DIEs that refer to them through `DW_AT_signature`. The file also includes `.debug_gnu_pubnames` and `.debug_gnu_pubtypes`, which are the index-like structures under test.

## Control Flow
Runtime control flow is a straight-line `main` function that saves `argc` and `argv`, loads several `argv[argc + n]` values into local stack slots, returns zero, and has no calls. Debug-info flow is more significant: the skeleton CU points at `main.dwo` through `DW_AT_GNU_dwo_name` and `DW_AT_GNU_dwo_id`; the `.dwo` CU describes `main`, parameters, local variables, and type declarations; the type declarations resolve through separate split type units.

## Dependencies
The fixture depends on the assembler accepting ELF section flags for split DWARF sections such as `.debug_types.dwo`, `.debug_info.dwo`, `.debug_str.dwo`, `.debug_str_offsets.dwo`, and `.debug_line.dwo`. It also depends on consumers understanding GNU DWARF v4 split-DWARF extensions: `DW_FORM_GNU_str_index`, `DW_FORM_GNU_addr_index`, `DW_AT_GNU_dwo_name`, `DW_AT_GNU_dwo_id`, and `DW_AT_GNU_addr_base`.

## Integration Points
BOLT tests can assemble this file into an object or linked binary, run BOLT debug-info rewriting, and inspect that split type units and GNU pub indexes remain coherent. The fixture is especially relevant to code that maps old to new DIE offsets, rewrites address tables, preserves type signatures, and emits or validates `.gdb_index`/GNU pubnames data for split DWARF.

## Risks
The high-risk area is offset stability across `.debug_info.dwo`, `.debug_types.dwo`, `.debug_str_offsets.dwo`, and GNU pub sections: a small size change can invalidate encoded offsets. Another risk is confusing skeleton and split-unit address forms because the skeleton uses real addresses while the `.dwo` unit uses indexed forms. Type signatures are fixed constants, so edits to type DIE content can make the signatures semantically stale.

## Test/Build Signals
Useful signals are successful assembly, `llvm-dwarfdump` output showing one skeleton CU, one split CU, two split type units, valid `DW_AT_signature` references, and readable `.debug_gnu_pubnames`/`.debug_gnu_pubtypes`. A BOLT regression should also confirm that rewritten output keeps `main.dwo` linkage and type lookup intact.
