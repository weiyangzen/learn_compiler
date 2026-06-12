# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/AnnotateHighlightings.cpp

## Purpose
Defines a hidden debugging tweak that inserts comments before semantic highlighting tokens in the current file.

## Important APIs/data structures
- `class AnnotateHighlightings : public Tweak` is always preparable and hidden.
- Uses `HighlightingToken` from semantic highlighting.
- Builds `tooling::Replacements` inserting comments with token kind and modifiers.

## Control flow
`prepare` always returns true. `apply` finds the selected enclosing declaration if any, temporarily narrows AST traversal scope to it, collects semantic highlightings including inactive-region tokens, restores the previous traversal scope, converts token positions to offsets, and inserts comments at token starts.

## Dependencies
Depends on `SemanticHighlighting.h`, `Tweak.h`, LLVM scoped printer/string conversion, source-position conversion helpers, and Clang source manager replacements.

## Integration points
Registered as a hidden refactor action for diagnostics/debugging. It uses the same semantic-highlighting pipeline as normal clangd highlighting and returns a normal main-file edit.

## Risks
It mutates AST traversal scope temporarily, so restoration is essential. Insertions are many and overlapping behavior depends on `tooling::Replacements` ordering. It asserts tokens are single-line and returns errors if position-to-offset conversion fails.

## Test/build signals
Tests should verify hidden visibility, full-file versus selected-decl behavior, modifier comment rendering, inactive-region inclusion, and traversal-scope restoration. Build signal is linkage against semantic highlighting support.
