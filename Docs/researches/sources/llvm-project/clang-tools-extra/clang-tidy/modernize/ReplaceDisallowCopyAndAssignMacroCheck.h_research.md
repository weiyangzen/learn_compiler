# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/ReplaceDisallowCopyAndAssignMacroCheck.h

## Purpose
Declares the macro replacement check for `DISALLOW_COPY_AND_ASSIGN`-style patterns.

## Important APIs/Data Structures
`ReplaceDisallowCopyAndAssignMacroCheck` derives from `ClangTidyCheck`, stores `MacroName`, exposes `getMacroName`, and overrides `registerPPCallbacks` plus `storeOptions`.

## Control Flow
Unlike AST-based checks, this class works through preprocessor callbacks only. It is enabled in C++11 and later because deleted functions are required.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered by the modernize module. The header documents the before/after class-member declaration transformation.

## Risks
Because matching happens before semantic analysis, the callback cannot verify that the macro is inside a class or that the argument names the surrounding class.

## Test/Build Signals
Build verifies PP callback override signatures. Tests should validate the documented transformation and language gate.
