# Research: sources/llvm-project/clang-tools-extra/clangd/SemanticSelection.h

## Purpose

`SemanticSelection.h` declares clangd features that identify editor-useful ranges around source code: AST-derived semantic selection ranges and pseudoparser-derived folding ranges.

## Important APIs/Data Structures

- `getSemanticRanges(ParsedAST &AST, Position Pos)` returns an `llvm::Expected<SelectionRange>` containing nested LSP selection ranges around a cursor.
- `getFoldingRanges(const std::string &Code, bool LineFoldingOnly)` returns an `llvm::Expected<std::vector<FoldingRange>>` for editor folding.
- The header uses clangd protocol structures `Position`, `SelectionRange`, and `FoldingRange`, and exposes `ParsedAST` directly through its include.

## Control Flow

Consumers call `getSemanticRanges()` after AST construction when they need semantic expansion from a cursor position. They call `getFoldingRanges()` with raw code when folding can be computed independently of AST parsing. Both APIs use `Expected` so invalid positions or parser/conversion failures can be propagated to LSP handlers.

## Dependencies

The header includes `ParsedAST.h`, `Protocol.h`, and LLVM error support. It also includes standard string/vector headers for the folding API.

## Integration Points

The declarations are consumed by clangd LSP handlers for selection ranges and folding ranges. The split between AST and raw-code APIs lets clangd serve folding cheaply while using the full AST for selection when available.

## Risks

Including `ParsedAST.h` makes this a heavier public header than a forward declaration would. Callers must preserve the distinction between semantic AST selection and heuristic folding, especially because folding does not validate source via full parsing.

## Test/Build Signals

Build signals are the implementation in `SemanticSelection.cpp` and unit coverage in `SemanticSelectionTests.cpp`. Useful test signals include successful propagation of invalid-position errors, correct empty-range fallback for selection, and stable folding behavior with `LineFoldingOnly` enabled and disabled.
