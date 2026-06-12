# Research: sources/llvm-project/clang-tools-extra/clangd/support/DirectiveTree.cpp

## Purpose

Implements parsing, branch selection, directive stripping, and range pairing for preprocessor directive structure in clangd's pseudo-parser.

## Important APIs and Data Structures

`DirectiveParser`, `BranchChooser`, `Preprocessor`, `RangePairer`, `DirectiveTree::parse()`, `chooseConditionalBranches()`, `DirectiveTree::stripDirectives()`, and `pairDirectiveRanges()` are central.

## Control Flow

Parsing walks raw tokens, groups ordinary code, directives, and nested conditionals. Branch choosing scores alternatives while respecting simple `#if 0/1` and avoiding `#error`. Stripping emits only code from selected branches, and range pairing records conditional directive spans.

## Dependencies

Depends on clang token kinds, identifier table, clangd `TokenStream`, LLVM formatting, variants, and optional values.

## Integration Points

Feeds the pseudo-parser by converting preprocessor-heavy source into a more parseable token stream.

## Risks

Conditional choices are heuristic and independent, so selected branches may be globally inconsistent. Directive detection also depends on lexed `StartsPPLine` flags.

## Test and Build Signals

Signals are pseudo-parser tests for nested conditionals, `#if 0/1`, comments before directives, `#error` avoidance, stripping, and directive range pairing.
