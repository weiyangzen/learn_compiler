# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/PreferIsaOrDynCastInConditionalsCheck.cpp

## Purpose
Implements diagnostics and fix-its that prefer `isa`, `dyn_cast`, or `isa_and_nonnull` patterns in LLVM conditionals.

## Important APIs/Data Structures
Important APIs include a local `isMacroID` matcher, matcher factories for LLVM casting callees, and `check()` branches for condition variables, conditional expressions, and `&&` null-check patterns.

## Control Flow
Matchers find `cast` in condition variables, `cast` or `dyn_cast` used directly as a condition in `if`, `for`, `while`, and `do`, plus `var && isa<T>(var)` style binary operators outside `Casting.h`. `check()` rewrites `cast` condition variables to `dyn_cast`, direct conditional `cast`/`dyn_cast` to `isa`, and identical null-test operands plus `isa` to `isa_and_nonnull`, preserving qualifiers/template text with lexer source extraction.

## Dependencies
Depends on Clang AST matchers, `Lexer`, AST expression classes, and LLVM `formatv`.

## Integration Points
Registered as `llvm-prefer-isa-or-dyn-cast-in-conditionals`. It encodes LLVM casting idioms and complements `llvm-redundant-casting`.

## Risks
Source-text comparison for `var && isa<T>(var)` is conservative and skips semantically equivalent but textually different expressions. Macro calls and member calls are deliberately excluded. The `isa_and_nonnull` choice is documented as policy-sensitive.

## Test/Build Signals
Build signal is compilation in `clangTidyLLVMModule`. Tests should cover conditional `cast`, `dyn_cast`, condition variables, loop conditions, macro exclusions, member-call exclusions, `var && isa` rewrite, and mismatched operands.
