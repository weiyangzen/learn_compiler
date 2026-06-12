# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/HeaderIncludeCycleCheck.h

## Purpose
Declares the preprocessor-only clang-tidy check that detects cyclic `#include` dependencies between user headers.

## Important APIs/Data Structures
`HeaderIncludeCycleCheck` derives from `ClangTidyCheck`, overrides `registerPPCallbacks` and `storeOptions`, and stores an `IgnoredFilesList` vector.

## Control Flow
The implementation does not use AST matchers. It installs preprocessor callbacks that maintain include stack state and diagnose cycles during preprocessing.

## Dependencies
Includes clang-tidy base APIs and `std::vector`. The implementation supplies regex, path, and preprocessor details.

## Integration Points
Registered as a misc module check and configured via `IgnoredFilesList`.

## Risks
Because state is private to the PP callback, option parsing must happen before callback construction. Regex strings are not declared validated in the header.

## Test/Build Signals
Build should validate the `registerPPCallbacks` override. Tests should instantiate the check through clang-tidy with include path fixtures.
