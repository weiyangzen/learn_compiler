# Research: sources/llvm-project/clang-tools-extra/clangd/Format.h

## Purpose
Declares clangd adapters around clang-format for incremental formatting and cursor-position preservation.

## Important APIs and Data Structures
`formatIncremental()` returns a sorted vector of `tooling::Replacement` edits around newly inserted text and the cursor. `transformCursorPosition()` computes the cursor offset after applying sorted replacements.

## Control Flow
Callers provide the already-updated code, cursor offset, inserted text, and clang-format style. Returned replacements may edit before and after the cursor separately to preserve cursor semantics.

## Dependencies
Uses clang-format style and clang tooling replacements plus LLVM `StringRef`.

## Integration Points
Used by format-on-type and editor-triggered incremental formatting where full-file formatting would be too broad or would disturb the cursor.

## Risks
The API intentionally returns `std::vector<Replacement>` instead of merged `tooling::Replacements`; callers must preserve order and cursor-splitting behavior. It formats limited ranges and is not a full substitute for document formatting.

## Test and Build Signals
Tests should cover newline insertion, brace splitting, comment continuation, edits on both sides of the cursor, and cursor transformation through replacements.
