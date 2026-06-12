# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/PreferRegisterOverUnsignedCheck.h

## Purpose
Declares the LLVM check that prefers `llvm::Register` over `unsigned` for register values.

## Important APIs/Data Structures
`PreferRegisterOverUnsignedCheck` derives from `ClangTidyCheck`, gates to C++, and overrides matcher registration and `check`.

## Control Flow
The header defines a standard clang-tidy matcher-check flow with no persistent state.

## Dependencies
Depends on `../ClangTidyCheck.h` and Clang matcher types referenced in virtual methods.

## Integration Points
Registered in the LLVM module as `llvm-prefer-register-over-unsigned`.

## Risks
API risk is low; all policy and fix-it behavior lives in the implementation. Removing the C++ gate could make the check run on unsupported languages.

## Test/Build Signals
Build signal is module compilation and registration tests for the check name.
