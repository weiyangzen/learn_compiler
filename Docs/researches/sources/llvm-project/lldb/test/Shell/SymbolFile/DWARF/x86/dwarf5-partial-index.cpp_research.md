# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwarf5-partial-index.cpp

## Purpose
This C++ test verifies LLDB behavior when a linked executable contains a partial DWARF v5 accelerator index: one object has `.debug_names`/pubnames and another does not. Both variables named `foo` must still be found.

## Important APIs/Data Structures
The source conditionally emits globals under `ONE` and `TWO`. Important generated data includes one object compiled with `-gpubnames`, one with `-gno-pubnames`, and the final linked debug info containing both indexed and unindexed compile units.

## Control Flow
The first compile uses `-DONE -gdwarf-5 -gpubnames` and verifies section names with `llvm-readobj`. The second uses `-DTWO -gdwarf-5 -gno-pubnames`. After linking with `ld.lld`, `lldb-test symbols --find=variable --name=foo` must return two variables.

## Dependencies
Requires `lld`. Depends on clang, `llvm-readobj`, lld, `lldb-test`, and FileCheck.

## Integration Points
This integrates accelerator-index lookup with fallback manual indexing for compile units missing `.debug_names`.

## Risks
Risks include trusting the partial index as complete and missing unindexed CUs, or disabling the accelerator entirely and regressing performance/coverage.

## Test and Build Signals
Passing signals are a valid indexed section in the first object and `Found 2 variables` with two `foo` declarations in the final executable.
