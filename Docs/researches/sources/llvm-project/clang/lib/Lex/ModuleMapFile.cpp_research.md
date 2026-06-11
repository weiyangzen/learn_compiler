# Research: sources/llvm-project/clang/lib/Lex/ModuleMapFile.cpp

Source group: `group-004947-a52749ea9cad`
Grouped report: `Docs/researches/groups/group-004947-a52749ea9cad_research.md`

## `sources/llvm-project/clang/lib/Lex/ModuleMapFile.cpp`
Purpose: parses module map source text into a lightweight AST (`ModuleMapFile` and nested decl structs) used later by `ModuleMap.cpp`.

Important symbols and behavior:
- `MMToken` is a custom reduced token type for module map grammar; it stores token kind, raw source location, and either string slice or integer value.
- `modulemap::parseModuleMap` sets up a raw `Lexer` in C99 mode, optionally starting at `Offset`, then drives `ModuleMapFileParser`.
- `ModuleMapFileParser` methods implement the grammar:
  - top level: `parseTopLevelDecls`
  - modules / submodules: `parseModuleDecl`
  - extern module maps: `parseExternModuleDecl`
  - members: `parseConfigMacrosDecl`, `parseConflictDecl`, `parseExportDecl`, `parseExportAsDecl`, `parseUseDecl`, `parseRequiresDecl`, `parseHeaderDecl`, `parseExcludeDecl`, `parseUmbrellaDirDecl`, `parseLinkDecl`
  - helpers: `consumeToken`, `skipUntil`, `parseModuleId`, `parseOptionalAttributes`
- `consumeToken` lexes raw tokens and translates keywords manually; it ignores comments, rejects string UDLs, parses numeric literals as plain integers, and treats `#pragma clang module contents` as end-of-file.
- `parseHeaderDecl` also parses inline `{ size ... mtime ... }` attributes for lazy file resolution.
- `parseOptionalAttributes` recognizes `[system]`, `[extern_c]`, `[exhaustive]`, and `[no_undeclared_includes]`; unknown attributes warn but still parse through.
- Dump support at bottom prints a simplified AST view.

Dependencies:
- Uses Clang raw lexer/token kinds, `SourceManager`, `DiagnosticsEngine`, and AST node types from `clang/Lex/ModuleMapFile.h`.
- Feeds directly into `ModuleMapLoader` in `ModuleMap.cpp`.

Integration role:
- Syntax front-end for module maps; it intentionally stops at a simple AST and leaves semantic validation/materialization to `ModuleMap`.
- `Offset` support enables incremental/partial parsing flows.

Risks:
- This parser is deliberately permissive in some places and recovery-oriented in others; downstream code must tolerate partial ASTs after diagnostics.
- `consumeToken`’s special handling of `#pragma clang module contents` is easy to miss but affects parse termination.
- String literal handling strips surrounding quotes by pointer arithmetic; correctness depends on raw lexer token invariants.

Study notes:
- Best file for understanding module map grammar accepted by Clang.
- Compare parser productions here with `ModuleMapLoader` handlers to see where syntax validation stops and semantic validation begins.
