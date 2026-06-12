# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SignedBitwiseCheck.cpp

## Purpose
Warns on bitwise operators used with signed integer operands, with special handling for standard bitmask enum patterns and positive integer literal suppression.

## Important APIs/Data Structures
`SignedBitwiseCheck` is a `ClangTidyCheck` with option `IgnorePositiveIntegerLiterals`; it builds matchers for binary and unary bitwise operations and helper matchers for signedness. Includes visible here: `SignedBitwiseCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`. Defined functions/methods include `SignedBitwiseCheck::SignedBitwiseCheck`, `SignedBitwiseCheck::storeOptions`, `SignedBitwiseCheck::registerMatchers`, `SignedBitwiseCheck::check`. Option keys/constants referenced here include `, false)) {}

void SignedBitwiseCheck::storeOptions(ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 3 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `use of a signed integer operand with a `.

## Control Flow
Matcher registration binds signed operands/operators except allowed literal or bitmask cases; `check()` inspects bound nodes and emits diagnostics for suspicious signed bitwise usage.

## Dependencies
Uses AST context, AST matchers including internal matcher combinators, option storage, and Clang integer type classification. Includes visible here: `SignedBitwiseCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`. Defined functions/methods include `SignedBitwiseCheck::SignedBitwiseCheck`, `SignedBitwiseCheck::storeOptions`, `SignedBitwiseCheck::registerMatchers`, `SignedBitwiseCheck::check`. Option keys/constants referenced here include `, false)) {}

void SignedBitwiseCheck::storeOptions(ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 3 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `use of a signed integer operand with a `.

## Integration Points
Runs as a configurable bugprone check; option state is serialized through `storeOptions` for clang-tidy config files.

## Risks
Signedness through typedefs, promotions, and enum bitmask idioms can be hard to classify; loosening literal handling can hide real bugs.

## Test/Build Signals
Build/test signals include both unary and binary operators, option toggles, std bitmask exclusions, and diagnostic binding for operand/operator locations.
