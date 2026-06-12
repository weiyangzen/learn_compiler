# Research: sources/llvm-project/lld/test/ELF/debug-line-obj.s

## Purpose
Ensures undefined-symbol diagnostics use correct source locations from DWARF v5 `.debug_line` when function sections have overlapping unrelocated offsets.

## Important APIs/Data Structures
Reduced clang output with `.text._Z3barv`, `.text._Z3bazv`, `.loc` directives, DWARF v5 string offsets, address/range lists, and unresolved `_Z3foov` calls.

## Control Flow
The object is assembled with `-dwarf-version=5` and linked expecting undefined `foo()`. FileCheck requires two references, one from `test.cpp:2` in `bar()` and one from `test.cpp:3` in `baz()`.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, and `FileCheck`.

## Integration Points
Covers lld's line-table lookup after relocations across multiple function sections and C++ demangling in diagnostics.

## Risks
If lld uses raw unrelocated offsets, both errors can map to the wrong line/function or lose per-section distinction.

## Test/Build Signals
The undefined symbol error for `foo()` includes exactly the checked `test.cpp:2` and `test.cpp:3` references with `bar()`/`baz()`.
