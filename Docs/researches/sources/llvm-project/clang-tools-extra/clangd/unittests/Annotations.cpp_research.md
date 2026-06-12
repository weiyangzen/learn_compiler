# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/Annotations.cpp

## Purpose
`Annotations.cpp` implements clangd-specific conversions from LLVM test annotations expressed as byte offsets into LSP `Position` and `Range` objects.

## Important APIs/Data Structures
The implemented methods are `Annotations::point()`, `pointWithPayload()`, `points()`, `pointsWithPayload()`, `range()`, `rangeWithPayload()`, `ranges()`, and `rangesWithPayload()`. The local helper `toLSPRange()` converts an `llvm::Annotations::Range` into a clangd `Range`. Conversion uses `offsetToPosition(code(), Offset)` from `SourceCode.h`.

## Control Flow
Each method delegates to the inherited `llvm::Annotations` offset-based API, then maps offsets to LSP line/character positions over the annotation-stripped code. Vector-returning methods reserve the output size and transform each point or range, preserving annotation payload strings.

## Dependencies
The file depends on `Annotations.h`, `SourceCode.h`, `Protocol.h` types through the header, LLVM annotations, and standard vectors/pairs via included declarations.

## Integration Points
Almost every clangd unit test that marks cursor positions or expected ranges uses this adapter. It provides a stable bridge between compact annotated source literals and clangd APIs that operate in LSP coordinates.

## Risks
Correctness depends on `offsetToPosition()` matching the offset encoding expected by tests. Multi-byte text, newline normalization, and payload preservation are the important edge cases. A mismatch here can cause broad test failures that appear to belong to unrelated clangd features.

## Test/Build Signals
Build success with `Annotations.h` and `SourceCode.h` validates declarations. Runtime validation is indirect through all clangd tests using annotated cursor/range literals; failures generally appear as incorrect expected `Position` or `Range` comparisons.
