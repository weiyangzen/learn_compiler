# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/InitVariablesCheck.h

## Purpose
Declares the check that finds uninitialized local variables and can insert initializers/includes.

## Important APIs/data structures
Stores an `IncludeInserter` and `MathHeader`, overrides option storage, PP callback registration, matcher registration, and diagnostics.

## Control flow
Construction configures include insertion style from local/global options and stores the header used for floating-point `NAN` fixes.

## Dependencies
Depends on `ClangTidyCheck.h`, `IncludeInserter`, and option utilities.

## Integration points
Included by implementation and the CppCoreGuidelines module.

## Risks
The include inserter requires PP callback registration; missing that callback would produce incomplete fix-its.

## Test/build signals
Build tests validate includes; behavior tests should assert fix-it and include insertion output.

## Additional scope note
The embedded `IncludeInserter` means the header owns not only diagnostic behavior but also source-edit integration for adding the math header when floating variables are initialized with `NAN`.
