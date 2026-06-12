# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/FormatvStringCheck.cpp

## Purpose
Implements validation for `llvm::formatv`-style format strings against the argument pack supplied at a call site.

## Important APIs/Data Structures
Important structures are local `ParseResult`, `parseFormatvString`, the `Functions` vector, the `AdditionalFunctions` option, and matcher/check methods. The parser records referenced indices and the maximum index used.

## Control Flow
The constructor parses configured additional function names and appends `::llvm::formatv` and `::llvm::createStringErrorV`. Matchers select template instantiations with at least one argument. `check()` derives the format-string argument position from the function template parameter pack, requires a string literal, parses replacement fields, reports parse errors, reports too few format arguments, then diagnoses unused argument indices with `SmallBitVector`.

## Dependencies
Depends on Clang AST expressions and template declarations, AST matchers, clang-tidy options utilities, LLVM `Expected`, `SmallVector`, `SmallBitVector`, and error formatting.

## Integration Points
Registered as `llvm-formatv-string` by the LLVM module. The `AdditionalFunctions` option lets downstream code reuse the checker for APIs with the same signature shape.

## Risks
The parser handles escaped opening braces and simple index/layout/format syntax, but it is not a full `formatv` implementation. Non-literal format strings are ignored. Deriving the format argument from template signature assumes a trailing parameter pack convention.

## Test/Build Signals
Build signal is inclusion in `clangTidyLLVMModule`. Tests should cover automatic indices, explicit indices, mixed modes, escaped braces, unterminated braces, invalid indices, missing arguments, unused arguments, and custom additional functions.
