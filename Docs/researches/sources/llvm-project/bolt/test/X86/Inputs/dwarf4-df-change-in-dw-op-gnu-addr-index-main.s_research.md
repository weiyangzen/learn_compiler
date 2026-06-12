# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-change-in-dw-op-gnu-addr-index-main.s

## Purpose
This split-DWARF v4 fixture stresses BOLT's handling of `DW_OP_GNU_addr_index`-style location expressions and address-table changes. It uses globals, an inlined `use` function with static local initialization, location lists, ranges, and address-indexed low PCs.

## Important APIs/data structures
Executable symbols include `_Z3usePiS_`, `main`, globals `x` and `y`, static local `_ZZ3usePiS_E3Foo`, and guard `_ZGVZ3usePiS_E3Foo`. The skeleton CU has `DW_AT_GNU_ranges_base`, `DW_AT_GNU_addr_base`, and `.debug_ranges`. The DWO contains variable DIEs with location expressions beginning with byte `251` (`DW_OP_GNU_addr_index`), formal-parameter location lists `.Ldebug_loc0` through `.Ldebug_loc3`, an abstract inline `use`, an inlined-subroutine range in `main`, and public names/types.

## Control flow
`use` checks the static-local guard, optionally calls `__cxa_guard_acquire`, initializes `Foo` from `*x + *y`, releases the guard, then mutates `*x` and `*y`. `main` initializes `x` and `y`, contains an inlined copy of the static-local guard sequence and mutation logic, then returns zero. The range list `.Ldebug_ranges0` covers discontiguous inlined `use` code in `main`.

## Dependencies
The file depends on C++ guard runtime symbols (`__cxa_guard_acquire`, `__cxa_guard_release`), split-DWARF GNU forms, `.debug_ranges`, `.debug_loc.dwo`, and the address table entries used by both low-PC attributes and location expressions. It assumes BOLT updates address-index operands consistently across DIE attributes and DWARF expressions.

## Integration points
BOLT integration centers on address-table rewriting: global variable locations, static-local location, subprogram low PCs, inlined-subroutine ranges, and location-list range starts all share `.debug_addr` indices. The file also integrates with public-name emission for `use::Foo`, `x`, `y`, `use`, and `main`.

## Risks
The main risk is treating `DW_OP_GNU_addr_index` operands differently from `DW_FORM_GNU_addr_index` attributes. If BOLT rewrites only DIE attributes, variable locations for `Foo`, `x`, or `y` can point to stale addresses. Another risk is that the inlined-subroutine range is relative to `.debug_ranges`; converting low/high PC forms incorrectly could break the intended range-list coverage.

## Test/build signals
Expected signals are successful assembly and dwarfdump output showing valid address-indexed locations for `Foo`, `x`, and `y`; valid formal-parameter location lists; valid inlined-subroutine ranges; and stable GNU pubnames/pubtypes after BOLT rewrites the binary.
