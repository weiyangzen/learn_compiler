# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-ftypes-split-dwarf.s

## Purpose
This is the main split-DWARF v5 input for a fixture involving function types and type units. It defines `main`, emits skeleton debug info for the linked object, detailed `.dwo` compile-unit/type-unit data, and public-name/type indexes for validating split-DWARF preservation.

## Important APIs/Data Structures
The exported function is `main`. Debug sections include multiple `.debug_info.dwo` units, normal `.debug_info` skeleton data, `.debug_abbrev`, `.debug_abbrev.dwo`, `.debug_str_offsets`, `.debug_str_offsets.dwo`, `.debug_str`, `.debug_str.dwo`, `.debug_line.dwo`, `.debug_addr`, `.debug_gnu_pubnames`, `.debug_gnu_pubtypes`, and `.debug_line`. DIEs include `DW_TAG_skeleton_unit`, `DW_TAG_type_unit`, `DW_TAG_compile_unit`, `DW_TAG_subprogram`, `DW_TAG_formal_parameter`, `DW_TAG_variable`, and `DW_TAG_structure_type`.

## Control Flow
`main` is a small function with stack setup, argument handling, and return. The debug flow is split: the skeleton unit records the linked address range and names `main.dwo`; the `.dwo` units contain type units for structures such as `Foo` and `Foo2`, then a compile unit with `main`, parameters, locals, and signature references.

## Dependencies
The file depends on DWARF v5 split-DWARF encoding, type-unit signatures, address tables, dwo string tables, and GNU pubnames/pubtypes. It pairs with the helper split-DWARF input that defines `_Z3foov` and its own skeleton/dwo units.

## Integration Points
This file stresses BOLT integration with split debug info where linked-object address updates must remain compatible with external `.dwo`-style detail. Public type entries for `Foo`, `Foo2`, `int`, and `char`, plus `main.dwo`, are key lookup points.

## Risks
Risks include invalidating type-unit signatures, desynchronizing skeleton address ranges from `.debug_addr`, rewriting `.debug_info.dwo` offsets incorrectly, or dropping `.debug_line.dwo`. The presence of both normal and dwo string-offset sections makes base selection a common failure mode.

## Test/Build Signals
There are no inline test directives. Build signals are successful assembly, a v5 skeleton unit naming `main.dwo`, valid `.debug_info.dwo` type and compile units, a populated `.debug_line.dwo`, and public-name/type tables that still identify `main`, `Foo`, `Foo2`, `int`, and `char`.
