# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/Rename.cpp

## Purpose
Implements clangd symbol rename. It combines AST-based rename for the current file with index-based rename for other files, validates rename targets and names, supports Objective-C selector pieces, and heuristically adjusts stale indexed ranges.

## Important APIs/data structures
- `rename(const RenameInputs&)` is the main entry point returning `RenameResult`.
- `RenameSymbolName` models single identifiers and multi-piece Objective-C selectors.
- `SymbolRange` groups one or more LSP ranges belonging to a symbol occurrence.
- `buildRenameEdit`, `adjustRenameRanges`, `getMappedRanges`, and `renameRangeAdjustmentCost` are exposed helpers for tests.
- Internal helpers cover canonicalization (`canonicalRenameDecl`), target lookup, name validation, same-scope conflict detection, local occurrence collection, index reference lookup, and Objective-C selector token scanning.

## Control flow
The main flow resolves the cursor to a spelled identifier, rejects macros, finds canonical rename declarations through selection/target analysis, filters ambiguous using declarations, checks the new name, and rejects unsupported/non-indexable/system/generated symbols. It then builds current-file edits by walking explicit AST references. For local function-scope symbols, those edits are the complete result. If an index and filesystem are available, it queries indexed refs for non-main-file occurrences, includes virtual overrides when needed, reads each affected file, adjusts stale ranges against lexed identifier candidates, and builds edits for every file. The final `RenameResult` includes target range, placeholder, local ranges, and global edits when complete.

## Dependencies
Depends on clangd AST helpers (`FindTarget`, `Selection`, `ParsedAST`, `SourceCode`), symbol/index APIs (`SymbolCollector`, `SymbolIndex`, refs and relations requests), token buffers, source manager, LLVM tracing/logging/json/string utilities, and clang declaration classes including Objective-C and C++ templates.

## Integration points
This is the server-side rename engine used by clangd LSP rename handling. It integrates with the index for cross-file refs, VFS for reading affected files, source-code conversion helpers for LSP ranges/offsets, and `Edit`/`FileEdits` for returning client-consumable changes.

## Risks
Cross-file rename is intentionally index based and may fail on stale or incomplete index data. Range adjustment is heuristic and rejects ambiguous near misses, but a wrong unique mapping would be high impact. Conflict detection is conservative and ignores subtle function overloading cases. Macro bodies are skipped or rejected. Objective-C multi-piece selector support depends on token scanning and has documented limitations for empty selectors and some selector-like constructs.

## Test/build signals
Tests should exercise local rename, cross-file index rename, stale-index range repair, virtual method hierarchy rename, Objective-C selectors, macro rejection/skipping, name conflicts, system/protobuf exclusions, and exact replacement construction. Build signal is successful compilation against clangd AST/index APIs and exported helper tests in the rename test suite.
