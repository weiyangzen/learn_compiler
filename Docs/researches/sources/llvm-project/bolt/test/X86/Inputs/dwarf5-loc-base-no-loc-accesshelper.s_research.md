# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-loc-base-no-loc-accesshelper.s

## Purpose
This assembly is a DWARF v5 location-list-base regression input derived from optimized C++ for `fooVar`, `useFoo(int *)`, and `foo(int)`. The file is explicitly marked as manually edited to remove a `DW_AT_location`, making it useful for testing consumers that see `DW_AT_loclists_base` even when some DIEs do not access the location list.

## Important APIs/Data Structures
Runtime symbols are `_Z6useFooPi`, `_Z3fooi`, and global object `fooVar`. The debug data includes `.debug_loclists` with one offset-table entry and a location list using `DW_LLE_offset_pair` ranges. The CU abbrev includes `DW_AT_low_pc`, `DW_AT_high_pc`, `DW_AT_addr_base`, and `DW_AT_loclists_base`; DIEs include variables, abstract and concrete subprograms, a pointer type, an inlined subroutine, and formal parameters.

## Control Flow
`useFoo` increments the pointed-to integer by four and returns. `foo` is optimized so the call to `useFoo(&x)` is represented by computing `argc + 4` directly in `%eax`; the location list tracks `x`/`argc` changing from `%edi` to `%eax`.

## Dependencies
The file depends on DWARF v5 `.debug_loclists`, `DW_FORM_addrx` address references, `.debug_addr`, string-offset tables, and line-table labels. It also depends on the manual absence of one location attribute.

## Integration Points
It is an input for BOLT debug-info rewriting around location-list bases. The key integration point is the CU-level loclists base: consumers must preserve or rewrite it even if a particular DIE path no longer contains a direct location attribute.

## Risks
The manually removed `DW_AT_location` makes the abbrev/data relationship intentionally non-generic. A tool that drops `DW_AT_loclists_base` because it does not find a matching location access can break remaining loclist users. Range offsets are relative to `.Lfunc_begin0`, so function reordering must update them coherently.

## Test/Build Signals
The file should assemble and produce `_Z6useFooPi`, `_Z3fooi`, `fooVar`, `.debug_loclists`, `.debug_addr`, and `.debug_info`. A meaningful validation signal is successful DWARF dump/rewrite with a retained loclists base and no invalid loclist reference after BOLT processing.
