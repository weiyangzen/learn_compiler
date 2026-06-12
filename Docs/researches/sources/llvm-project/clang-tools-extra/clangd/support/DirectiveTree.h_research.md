# Research: sources/llvm-project/clang-tools-extra/clangd/support/DirectiveTree.h

## Purpose

Declares the directive tree abstraction used to model preprocessor directives separately from C++ grammar tokens.

## Important APIs and Data Structures

Defines `DirectiveTree`, `Code`, `Directive`, `Conditional`, `Chunk`, `parse()`, `stripDirectives()`, stream operators, `chooseConditionalBranches()`, and `pairDirectiveRanges()`.

## Control Flow

Consumers parse a `TokenStream` into a tree, choose conditional branches, strip directives to produce parseable tokens, and optionally inspect paired directive ranges.

## Dependencies

Depends on clang token kinds, clangd `Token.h`, STL variants, optionals, and vectors.

## Integration Points

Integrated into clangd pseudo-parser and structural token analysis.

## Risks

The abstraction models directive structure only, not macro expansion or full preprocessor state.

## Test and Build Signals

Signals are compile coverage of pseudo-parser users and tests validating tree shape and stripped token streams.
