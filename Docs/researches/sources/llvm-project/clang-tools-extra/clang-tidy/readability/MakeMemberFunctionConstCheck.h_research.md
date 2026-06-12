# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/MakeMemberFunctionConstCheck.h

## Purpose
Declares the C++ readability check that suggests making eligible member functions `const`.

## Important APIs/Data Structures
`MakeMemberFunctionConstCheck` derives from `ClangTidyCheck`, has an inline constructor, gates language support to C++, and overrides matcher registration and checking.

## Control Flow
The implementation registers a C++ method matcher and emits fix-its for declarations/definitions. No options or persistent state are stored.

## Dependencies
Depends on `../ClangTidyCheck.h` and Clang language options.

## Integration Points
Implemented by `MakeMemberFunctionConstCheck.cpp`; registered by the readability module.

## Risks
The header's language gate is part of correctness because the implementation assumes C++ method constructs. Any future C-compatible behavior would require a separate design.

## Test/Build Signals
Build validates C++ gating and overrides. Tests should ensure the check is unavailable or silent outside C++ mode.
