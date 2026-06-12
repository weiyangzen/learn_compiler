# Research: sources/llvm-project/clang-tools-extra/clangd/InlayHints.h

## Purpose
This header declares clangd's entry point for computing LSP inlay hints over a parsed translation unit. It exposes a small configuration surface for block-end hint filtering and keeps the implementation details in `InlayHints.cpp`.

## Important APIs/Data Structures
`InlayHintOptions` currently contains `HintMinLineLimit`, the minimum brace-span height before a block-end hint is emitted. `inlayHints(ParsedAST&, std::optional<Range>, InlayHintOptions)` returns `std::vector<InlayHint>` and accepts an optional LSP range filter. The API depends on `Protocol.h` for `Range` and `InlayHint` and forward-declares `ParsedAST` to avoid exposing AST implementation headers.

## Control Flow
Callers provide a fully built `ParsedAST`; the implementation reads the current clangd config, traverses the AST, filters hints by the optional LSP range, and returns a deduplicated vector. The header itself does not own traversal or policy logic.

## Dependencies
The public dependency is intentionally narrow: `Protocol.h`, `<vector>`, and `std::optional` through the signature. Semantically, the function requires a live clang AST, token buffer, source manager, and config state supplied by `ParsedAST` and the implementation.

## Integration Points
This is the clangd feature boundary used by LSP handlers that answer `textDocument/inlayHint`. Returned `InlayHint` objects use protocol-level positions/ranges, so downstream JSON serialization remains outside this module.

## Risks
The option struct is small and easy to extend, but changes to defaults affect user-visible hint density. The function relies on `Config::current()` in the implementation, so callers cannot fully control enabled hint categories through this header alone.

## Test/Build Signals
Build coverage should catch signature drift with LSP and `ParsedAST`. Behavioral tests should cover range filtering, default `HintMinLineLimit`, and disabled config categories through clangd inlay-hint tests rather than this header directly.
