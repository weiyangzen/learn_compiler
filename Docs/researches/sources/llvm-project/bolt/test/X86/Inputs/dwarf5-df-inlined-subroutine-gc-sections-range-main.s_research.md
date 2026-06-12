# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-inlined-subroutine-gc-sections-range-main.s

## Purpose
This main fixture complements the helper inlined-subroutine/range test. It models `doStuff`, `doStuffSame`, and `main`, all emitted in function sections, with `main` containing inlined copies of the two helper-like functions.

## Important APIs/Data Structures
The code symbols are `_Z7doStuffi`, `_Z11doStuffSamei`, and `main`, each in a separate `.text.*` section. The debug payload includes skeleton and DWO units, `.debug_rnglists`, `.debug_addr`, string-offset sections, GNU pubnames, abstract subprogram DIEs, concrete subprogram DIEs, formal parameters, local variables, and inlined-subroutine DIEs for the calls inside `main`.

## Control Flow
`_Z7doStuffi` and `_Z11doStuffSamei` each test whether `val` is nonzero, increment it if so, and return it. `main` saves `argc` and `argv`, runs an inlined copy of `doStuff(argc)`, runs an inlined copy of `doStuffSame(argc)`, adds the two results, and returns the sum.

## Dependencies
The fixture depends on x86-64 function-section assembly, C++ mangled names, DWARF v5 split-DWARF range lists, address tables, line tables, and GNU pubnames. It does not require external callees because the interesting calls are represented as inlined bodies.

## Integration Points
It integrates with BOLT tests that remove or reorder function sections while preserving debug ranges for concrete and inlined subprograms. The `.debug_rnglists` contribution and `.text.*` section boundaries are key integration points for BOLT's range rewriter.

## Risks
The test is sensitive to section names, function labels, and the `.debug_rnglists` entries that enumerate discontiguous ranges. Changing the body of `main` can change both inlined range extents and local variable locations. Removing the out-of-line helper functions would reduce coverage for section garbage-collection behavior.

## Test/Build Signals
The command comment records `clang++ -ffunction-sections -g2 -gdwarf-5 -gsplit-dwarf`. Passing signals include successful assembly, three independent text sections, valid split-DWARF range lists, and BOLT output in which inlined-subroutine ranges still point at the rewritten `main` ranges after GC/section handling.
