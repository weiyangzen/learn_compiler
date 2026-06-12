# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-equals-delete-macros.cpp

## Purpose
This test verifies macro-aware diagnostics for `modernize-use-equals-delete` when disabled copy-assignment declarations are produced by macros.

## Important APIs/Data Structures
`MACRO(type)` expands to an assignment-operator declaration. Class `C` uses the macro in a private section to model an old non-copyable idiom.

## Control Flow
`%check_clang_tidy` runs with `modernize-use-equals-delete.IgnoreMacros: false`. The expected diagnostic reports that `= delete` should be used to prohibit a special member function.

## Dependencies
It depends on clang-tidy macro expansion tracking and the modernize check's private special-member detection.

## Integration Points
The file targets the check option controlling whether macro expansions are ignored.

## Risks
The covered risk is missing macro-origin declarations when users explicitly request macro diagnostics, or generating misleading source locations for expanded declarations.

## Test/Build Signals
The pass signal is the single expected warning on the macro-expanded private assignment operator.
