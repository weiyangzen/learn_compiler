# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/TwineLocalCheck.h

## Purpose
Declares the LLVM check that rejects local `llvm::Twine` variables.

## Important APIs/Data Structures
`TwineLocalCheck` derives from `ClangTidyCheck`, gates to C++, and overrides matcher registration and `check`.

## Control Flow
The header defines a simple matcher-based lifecycle with no options and no persistent state.

## Dependencies
Depends on `../ClangTidyCheck.h` for base class definitions.

## Integration Points
Registered in the LLVM module as `llvm-twine-local`.

## Risks
The class declaration is narrow; any include insertion or option support would require API expansion.

## Test/Build Signals
Build signal is module compilation and registration under the LLVM check name.
