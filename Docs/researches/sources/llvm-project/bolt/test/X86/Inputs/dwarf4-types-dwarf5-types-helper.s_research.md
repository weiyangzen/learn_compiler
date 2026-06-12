# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-types-dwarf5-types-helper.s

## Purpose
This helper fixture combines a small `foo()` function with DWARF type units encoded in `.debug_info` COMDAT sections using DWARF5-style type-unit layout. It represents helper-side structures `Foo2a` and `Foo3` used to stress mixed type-unit handling.

## Important APIs/Data Structures
The exported symbol is `_Z3foov`. The type-unit COMDAT contributions use signatures `1175092228111723119` and `-5451594423976726044` for structures with three and two `char *` members. The normal compile unit contains the `foo` subprogram, local variables `f` and `f2`, an `int` base type, declaration DIEs with `DW_AT_signature`, `.debug_str_offsets`, `.debug_addr`, `.debug_str`, and `.debug_line`.

## Control Flow
`foo()` builds a trivial stack frame, returns zero, and has no calls. Debug flow is richer: type units are emitted first, then the CU describes locals that refer to those type units by signature. Address-bearing attributes use indexed address-table entries, while strings use indexed string-offset entries.

## Dependencies
The fixture depends on DWARF5 type-unit and support-section conventions: `.debug_info` COMDAT groups for type units, `DW_AT_str_offsets_base`, `DW_AT_addr_base`, `.debug_str_offsets`, and `.debug_addr`. It also depends on stable type signatures and line-table labels.

## Integration Points
BOLT type handling must distinguish this layout from older `.debug_types` sections. The file integrates with mixed-version type-unit readers, address table rewriting for `_Z3foov`, string-offset table preservation, and signature-reference resolution from variables to type declarations.

## Risks
The largest risk is assuming all DWARF4-style type tests use `.debug_types`; this file intentionally places type units in `.debug_info` COMDAT sections. Another risk is treating the signed decimal form of a signature as a semantic difference from its unsigned section-group key. Indexed address and string forms also require per-CU base tracking.

## Test/Build Signals
Expected signals are successful assembly, dwarfdump output showing two type units in `.debug_info`, valid string/address bases, and local variables tied to `DW_AT_signature`. BOLT output should keep `_Z3foov` relocatable while preserving both type signatures.
