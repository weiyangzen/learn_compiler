# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/pass-by-value-ignore-macros.cpp

## Purpose
This test verifies the `modernize-pass-by-value.IgnoreMacros` option.

## Important APIs/Data Structures
- Two RUN lines set `IgnoreMacros: false` and `IgnoreMacros: true` with suffixes `DEFAULT` and `IGNORE`.
- `MACRO_CTOR(TYPE)` generates a class with a constructor that could be modernized.
- A normal struct `C` provides a non-macro baseline that should still warn under both configurations.

## Control Flow
The first run should diagnose macro-generated constructor code; the second should suppress the macro-generated warning. Both runs should diagnose the ordinary constructor in `C`.

## Dependencies
The file is self-contained and relies on clang-tidy option handling and macro source-location classification.

## Integration Points
This integrates pass-by-value with macro expansion filtering and check-option suffix testing.

## Risks
A regression could ignore the option, suppress too much by hiding ordinary code near macros, or emit unsafe fixes inside macro expansions.

## Test/Build Signals
Passing requires `CHECK-MESSAGES-DEFAULT` for the macro case, `CHECK-MESSAGES-IGNORE-NOT` for suppression, and warnings for the ordinary constructor in both runs.
