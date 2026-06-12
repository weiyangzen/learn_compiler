# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-ftypes-split-dwarf-helper.s

## Purpose
This helper input models DWARF v5 split DWARF for a small `foo` function. It contains both a skeleton unit in normal debug sections and the corresponding `.dwo` compile-unit content, exercising BOLT handling of split debug info with public names and public types.

## Important APIs/Data Structures
The exported function is `_Z3foov`. Debug structures include `.debug_info` with a `DW_TAG_skeleton_unit`, `.debug_info.dwo` with a `DW_TAG_compile_unit`, `.debug_abbrev`, `.debug_abbrev.dwo`, `.debug_str_offsets`, `.debug_str_offsets.dwo`, `.debug_str`, `.debug_str.dwo`, `.debug_addr`, `.debug_gnu_pubnames`, `.debug_gnu_pubtypes`, and `.debug_line`. Key attributes include `DW_AT_dwo_name`, `DW_AT_low_pc`, `DW_AT_high_pc`, and `DW_AT_addr_base`.

## Control Flow
`_Z3foov` is a small leaf function with one return path. The skeleton unit describes the linked object range and points to `helper.dwo`; the `.dwo` compile unit describes `foo`, its return type, and source identity.

## Dependencies
The file depends on DWARF v5 split-DWARF conventions, dwo string-offset tables, address tables, and GNU pubnames/pubtypes sections. It is the helper-side companion to `dwarf5-ftypes-split-dwarf.s`, which contains the main split-DWARF unit and type units.

## Integration Points
The important integration points are the skeleton-to-dwo relationship, `helper.dwo` naming, `_Z3foov` address range, and public name/type indexes. BOLT rewriting must update linked-object addresses while preserving `.dwo` references and type/public-name metadata.

## Risks
Risks include rewriting only the skeleton and leaving inconsistent dwo metadata, corrupting `.debug_str_offsets.dwo`, dropping GNU pubnames/pubtypes, or losing the address-base connection used by `DW_FORM_addrx`. Because split DWARF separates skeleton and detailed DIEs, consistency checks must cross sections.

## Test/Build Signals
There are no embedded `RUN` or `CHECK` lines. Signals are successful assembly of both normal and `.dwo` sections, a skeleton unit with `helper.dwo`, a `.debug_info.dwo` compile unit for `foo`, and intact `.debug_gnu_pubnames`/`.debug_gnu_pubtypes` entries for `foo` and `int`.
