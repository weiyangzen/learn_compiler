# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/IsolateDeclarationCheck.h

## Purpose
Declares the clang-tidy check that prefers one variable declaration per statement.

## Important APIs/Data Structures
`IsolateDeclarationCheck` derives from `ClangTidyCheck`, has an inline optionless constructor, and overrides matcher registration and check handling.

## Control Flow
The implementation matches multi-variable declarations and creates source replacements when possible. There is no special traversal override or stored state.

## Dependencies
Depends on `../ClangTidyCheck.h` and Clang matcher types through the base interface.

## Integration Points
Implemented by `IsolateDeclarationCheck.cpp`; registered by the readability module.

## Risks
The header is simple; behavioral risk is in implementation source-range recovery. Any future option would require adding state and option serialization here.

## Test/Build Signals
Build validates overrides. Tests should focus on implementation fix-it cases rather than header behavior.
