# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-debug-line-not-modified-helper-variable.s

## Purpose
This fixture defines only a global variable, `int Foo = 0`, with DWARF v5 debug information. It supports tests that verify BOLT does not rewrite or otherwise perturb `.debug_line` contributions for compile units without executable code needing layout updates.

## Important APIs/data structures
The exported data symbol is `Foo`. The DWARF model contains one compile unit, one external `DW_TAG_variable`, one `int` base type, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, and `.debug_line`. The variable location uses an address-index expression (`DW_OP_addrx` encoded as bytes `161, 0`) referencing the address table entry for `Foo`.

## Control flow
There is no function body and therefore no runtime control flow. The object contributes a data symbol and metadata only.

## Dependencies
The file depends on ELF object emission for a global BSS variable and DWARF v5 address-table semantics. It is intended to be linked with other line-table fixtures that contain functions.

## Integration points
BOLT should see this as a data-only CU. The integration surface is the debug-line preservation path, especially when BOLT rewrites other CUs in the same binary. The `.debug_addr` entry for `Foo` also exercises variable-location address indexes.

## Risks
If BOLT treats every CU as requiring line-table regeneration, this fixture can expose unwanted `.debug_line` churn. Rebuilding the assembly may change the absolute producer string or md5 file metadata, which may affect exact debug-section checks.

## Test/build signals
Good signals are successful assembly, `Foo` present as a global object, and post-BOLT `.debug_line` bytes or decoded rows for this CU matching the input expectation. The variable location should remain valid.
