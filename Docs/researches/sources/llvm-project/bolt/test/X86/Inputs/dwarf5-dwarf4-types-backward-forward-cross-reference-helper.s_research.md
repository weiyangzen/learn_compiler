# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-dwarf4-types-backward-forward-cross-reference-helper.s

## Purpose
This helper file provides DWARF v4 type units and compile units that intentionally contain backward and forward type references. It complements the DWARF v5 main cross-reference input by testing whether type signatures, manual labels, and reference offsets survive rewriting across DWARF versions.

## Important APIs/Data Structures
The exported functions are `_Z4foo2v` and `_Z4foo3v`. Debug structures include four COMDAT `.debug_types` units with DWARF version 4, `.debug_abbrev`, two `.debug_info` compile units, `.debug_str`, and `.debug_line`. Important DIEs are `DW_TAG_type_unit`, `DW_TAG_structure_type`, `DW_TAG_member`, `DW_TAG_pointer_type`, `DW_TAG_base_type`, `DW_TAG_compile_unit`, `DW_TAG_subprogram`, and `DW_TAG_variable`.

## Control Flow
Both functions are simple leaf functions returning integer constants or values represented by their source-level structs. The more important flow is in debug references: compile-unit variables point at ordinary offsets, type-unit signatures, and manually placed labels such as `.Lmanual_label` and `.Lmanual_label_forward`.

## Dependencies
The file depends on DWARF v4 `.debug_types`, COMDAT group handling, type signatures, and relocation of manual local labels. It can link with the corresponding main cross-reference input, which carries similar type structures in DWARF v5 form.

## Integration Points
The integration point is the type-reference graph. BOLT or another consumer must preserve references from compile units to type units, references between structures and members, and manually modified variable DIE abbreviations noted in comments. The exported functions provide concrete code ranges for the CUs.

## Risks
Risks include resolving forward labels too early, confusing `.debug_types` type-unit offsets with `.debug_info` offsets, dropping COMDAT grouping, or rewriting signed type signatures incorrectly. The manual comments marking abbreviation substitutions indicate this file is deliberately non-generic and should not be normalized blindly.

## Test/Build Signals
There are no inline `RUN` or `CHECK` lines. Build signals are successful assembly of `.debug_types` COMDAT sections, valid `.debug_info` version 4 units, exported `_Z4foo2v` and `_Z4foo3v`, and post-processing dumps that retain all type signatures and manual label references.
