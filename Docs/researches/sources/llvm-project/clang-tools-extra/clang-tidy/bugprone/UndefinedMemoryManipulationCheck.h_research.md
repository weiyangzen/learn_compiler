# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UndefinedMemoryManipulationCheck.h

## Purpose
Declares the check for undefined raw memory operations on non-TriviallyCopyable objects.

## Important APIs/data structures
The class is stateless and overrides `registerMatchers()` and `check()`.

## Control flow
The header exposes only the standard clang-tidy callback lifecycle; all matching logic lives in the `.cpp`.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration points
Included by the implementation; module registration is not part of the listed subset.

## Risks
Because there are no options or language gates here, future configurability would require ABI-visible class changes.

## Test/build signals
Build validation is from compiling the implementation; behavior validation is matcher-based clang-tidy tests.

## Additional scope note
As a declaration-only file, its main research value is the absence of options or language gating: callers get one fixed policy surface, and all semantic precision must come from the implementation and tests for non-trivially-copyable type matching.
