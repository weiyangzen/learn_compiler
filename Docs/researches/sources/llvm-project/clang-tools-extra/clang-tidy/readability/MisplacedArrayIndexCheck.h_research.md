# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/MisplacedArrayIndexCheck.h

## Purpose
Declares the readability check that flags `index[array]` syntax in favor of the conventional `array[index]` form.

## Important APIs/Data Structures
`MisplacedArrayIndexCheck` derives from `ClangTidyCheck`, has an inline optionless constructor, and overrides matcher registration and checking.

## Control Flow
The implementation registers an array-subscript matcher and emits diagnostics/fix-its for matched expressions. No persistent state is stored.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented by `MisplacedArrayIndexCheck.cpp`; registered by clang-tidy's readability module.

## Risks
The header is minimal; correctness depends on implementation matchers and source replacement constraints.

## Test/Build Signals
Build validates overrides. Tests should check both diagnostic-only and fix-it-producing cases.
