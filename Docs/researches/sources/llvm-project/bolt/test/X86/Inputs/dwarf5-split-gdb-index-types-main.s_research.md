# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-split-gdb-index-types-main.s

## Purpose
This fixture is the main translation unit for the DWARF5 split-DWARF gdb-index type coverage case. It provides a real `main` function plus split-DWARF skeleton and `.dwo` debug records that describe local variables and type-unit references. Its role is to exercise BOLT handling of type accelerator information when a main object and helper object both contribute split type metadata.

## Important APIs/Data Structures
The runtime API is the ELF `main` symbol. Debug APIs are the important part: `.debug_info` contains the skeleton compile unit, `.debug_info.dwo` contains split compile/type information, `.debug_abbrev` and `.debug_abbrev.dwo` define the compact DIE encodings, `.debug_str_offsets` and `.debug_str_offsets.dwo` index strings, `.debug_addr` indexes code addresses, and `.debug_gnu_pubnames`/`.debug_gnu_pubtypes` publish lookup names. The file uses DWARF5 indexed forms including `DW_FORM_strx1`, `DW_FORM_addrx`, `DW_FORM_ref4`, and type signatures via `DW_FORM_ref_sig8`.

## Control Flow
`main` is deliberately tiny: it builds a stack frame, manipulates local storage associated with the test types, and returns. The significant flow is the debug lookup path: a consumer starts at the skeleton CU, resolves `DW_AT_dwo_name` and base offsets, reads the `.dwo` compile/type units, follows type references/signatures, and checks public-name/type tables for names that should survive BOLT rewriting.

## Dependencies
The file depends on x86-64 ELF assembly, DWARF5 split-DWARF encodings, GNU pubnames/pubtypes conventions, and Itanium C++ ABI symbol names. It is designed to be linked with the helper fixture in the same test family so cross-object type-index behavior is observable.

## Integration Points
The main integration surface is with BOLT's DWARF rewriter and gdb-index/debug accelerator handling. The main object contributes the primary executable entry point and split-DWARF type records; the helper object contributes additional names and types. The outer test can then compare debug-index content before and after BOLT processing.

## Risks
The fixture is fragile because DIE offsets in `.debug_gnu_pubtypes`, string-offset table order, type-unit signatures, and `.debug_addr` indices are hand-authored constants. Reordering or inserting debug records without updating dependent tables can produce an object that assembles but fails debugger-index validation.

## Test/Build Signals
Expected signals are successful assembly/linking, a visible `main` function, DWARF5 split skeleton and `.dwo` sections in the object, and debug dump output showing public function/type names associated with the intended DIE offsets. The file has no direct test driver comments; the surrounding BOLT test owns invocation and assertions.
