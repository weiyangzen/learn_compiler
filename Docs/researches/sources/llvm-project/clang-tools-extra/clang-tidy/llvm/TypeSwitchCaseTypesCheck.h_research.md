# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/TypeSwitchCaseTypesCheck.h

## Purpose
Declares the LLVM check that simplifies `llvm::TypeSwitch::Case` type spelling.

## Important APIs/Data Structures
`TypeSwitchCaseTypesCheck` derives from `ClangTidyCheck`, inherits the base constructor, overrides matcher registration and `check`, and gates to C++.

## Control Flow
The control-flow contract is simple: match TypeSwitch case calls and process each call based on its explicit template argument and lambda parameter.

## Dependencies
Depends on `../ClangTidyCheck.h` and AST matcher types.

## Integration Points
Registered by the LLVM module as `llvm-type-switch-case-types`.

## Risks
No private state or options are declared; behavior changes require implementation edits only.

## Test/Build Signals
Build signal is successful compilation in `clangTidyLLVMModule`. Tests should ensure registration and C++ language gating.
