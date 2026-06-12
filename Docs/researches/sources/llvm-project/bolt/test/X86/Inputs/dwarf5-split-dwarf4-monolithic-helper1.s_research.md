# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-split-dwarf4-monolithic-helper1.s

## Purpose
This helper is a monolithic assembly representation of split DWARF v5 data for `helper1.cpp`. It defines `foo1(int)` and `fooVar1` while embedding both skeleton and `.dwo` debug sections in the same source.

## Important APIs/Data Structures
Runtime symbols are `_Z4foo1i` and `fooVar1`. Debug sections include `.debug_info` with a `DW_TAG_skeleton_unit`, `.debug_info.dwo` with the full compile unit, `.debug_loclists.dwo` with a `DW_LLE_base_addressx` list for local `x`, `.debug_abbrev.dwo`, `.debug_addr`, and GNU pubnames/pubtypes. The DWO ID ties the skeleton and split unit together.

## Control Flow
`foo1` is optimized to compute `argc + 4` with `leal 4(%rdi), %eax` and return. Source-level `useFoo(&x)` is represented by inline debug metadata instead of a call.

## Dependencies
The file depends on split-DWARF v5 conventions, address-table indices, DWO string sections, loclists in `.dwo`, and function-section placement via `.text._Z4foo1i`.

## Integration Points
It is a helper for split-DWARF monolithic tests involving multiple CUs and helper functions. BOLT must keep skeleton ranges, `.debug_addr` entries, `.debug_info.dwo` DIEs, and `.debug_loclists.dwo` base-address indices synchronized.

## Risks
Split debug sections embedded in one assembly file can be mistaken for ordinary non-split DWARF. The location list uses base address index `1`, so address-table rewrites must preserve the mapping to `_Z4foo1i`.

## Test/Build Signals
Expected signals include `_Z4foo1i`, `fooVar1`, skeleton unit type 4, split compile unit type 5, `.debug_loclists.dwo`, and GNU pubnames entries for `useFoo`, `foo1`, and `fooVar1`. DWARF validation should resolve the DWO ID and local variable loclist.
