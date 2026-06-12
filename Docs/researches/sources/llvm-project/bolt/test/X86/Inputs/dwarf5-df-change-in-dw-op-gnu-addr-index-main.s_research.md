# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-change-in-dw-op-gnu-addr-index-main.s

## Purpose
This assembly fixture models a DWARF v5 split-DWARF C++ object built from an optimized `main.cpp` where `use(int *, int *)` has a function-local static `Foo`, globals `x` and `y`, and `main` inlines `use`. It is aimed at BOLT tests that rewrite address-indexed debug expressions, especially transitions involving `DW_OP_GNU_addr_index`/address-table based operands after code layout changes.

## Important APIs/Data Structures
The executable symbols are `_Z3usePiS_`, `main`, global variables `x` and `y`, and the local static guard/data symbols `_ZGVZ3usePiS_E3Foo` and `_ZZ3usePiS_E3Foo`. The debug payload includes a skeleton unit in `.debug_info`, a full `.debug_info.dwo` compile unit, `.debug_loclists.dwo` entries for optimized parameter locations, `.debug_rnglists.dwo`, `.debug_addr`, and GNU pubnames/pubtypes. The debug DIE graph names `use`, `main`, `Foo`, `x`, `y`, `int`, and `char`.

## Control Flow
`_Z3usePiS_` checks the C++ guard byte, calls `__cxa_guard_acquire` and `__cxa_guard_release` when the static initializer must run, then adds four to `*x` and subtracts `Foo` from `*y`. `main` stores `argc` into `x`, computes `argc + 3` into `y`, then contains an inlined copy of the `use` guard and update logic before returning zero. The debug line, range, and location records use `.Ltmp*` labels to describe both out-of-line and inlined instruction ranges.

## Dependencies
The object depends on the x86-64 System V ABI, C++ name mangling, and the runtime guard helpers `__cxa_guard_acquire` and `__cxa_guard_release`. Debug data depends on DWARF v5 split-DWARF sections, address tables, range lists, location lists, string-offset tables, and GNU public-name tables.

## Integration Points
This file is intended to be assembled and linked as a BOLT test input, then consumed by BOLT's DWARF rewriter. It integrates with tests that verify address table entries, inlined-subroutine ranges, abstract origins, local static variables, and debug location expressions survive binary rewriting. The paired `.debug_addr` and `.debug_loclists.dwo` data are the most important surfaces for address-index remapping.

## Risks
The fixture is sensitive to exact label arithmetic and index ordering in `.debug_addr`, `.debug_loclists.dwo`, and `.debug_rnglists.dwo`; changing function layout or symbol names can invalidate expected BOLT output. The C++ guard calls introduce external relocations that must remain resolvable in the test harness. Because this is hand-maintained assembly, comments describing original source can drift from the encoded DIE offsets and string indexes.

## Test/Build Signals
The leading comment records a clang command: `clang++ -O2 -g -gdwarf-5 -gsplit-dwarf main.cpp`. Useful validation signals are successful assembly on x86-64, valid DWARF v5 split-DWARF decoding, preserved `.debug_addr` contribution structure, and BOLT test checks that rewritten debug expressions still point at the intended symbols and ranges.
