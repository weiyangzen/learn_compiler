# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/QualifiedAutoCheck.cpp

## Purpose
Implements `readability-qualified-auto`, diagnosing `auto` declarations that hide pointer/reference qualification and suggesting clearer `auto *`, `const auto *`, or `const auto &` forms.

## Important APIs/Data Structures
Key helpers include `findQualToken`, `getTypeSpecifierLocation`, `mergeReplacementRange`, `isPointerConst`, and `isAutoPointerConst`. A local `Qualifier` enum covers `const`, `volatile`, and `restrict`. Options are `AddConstToQualified`, `AllowedTypes`, and `IgnoreAliasing`.

## Control Flow
`registerMatchers` builds single-declaration matchers for normal and template-instantiation contexts, detects `auto` deduced to pointer types, and conditionally registers pointer/reference const insertion matchers. `check` handles three bindings: `auto` rewrites misplaced qualifiers into the `auto *` spelling; `auto_ptr` inserts `const` before `auto *`; `auto_ref` inserts `const` before `auto &`.

## Dependencies
Uses clang AST matchers, lexer utilities, custom matchers, option list parsing, `Lexer::makeFileCharRange`, and `SmallVector`.

## Integration Points
Registered by `ReadabilityTidyModule.cpp` as `readability-qualified-auto`. It integrates tightly with clang source ranges and fix-it generation.

## Risks
Macros, invalid file ranges, type aliases, and template substitutions can make fixes unsafe. The `IgnoreAliasing` option changes semantic breadth and can affect false positives.

## Test/Build Signals
Tests should cover pointer deduction, local cv/restrict qualifiers, allowed type exclusions, aliases, template instantiations, macro ranges, and `AddConstToQualified` on/off.
