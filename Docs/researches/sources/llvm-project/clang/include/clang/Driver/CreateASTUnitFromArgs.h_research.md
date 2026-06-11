# Research: sources/llvm-project/clang/include/clang/Driver/CreateASTUnitFromArgs.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/CreateASTUnitFromArgs.h`
- Purpose: convenience API for building an `ASTUnit` from command-line arguments for tooling use.
- Important symbols: `CreateASTUnitFromCommandLine(...)` accepts driver-style args plus diagnostics, resource path, preamble storage policy, remapped files, parsing/caching toggles, module format override, optional error AST sink, and optional VFS.
- Dependencies/integration: wraps frontend setup around `ASTUnit`; explicitly notes that preamble temp files live on the real FS, so any provided VFS must still see them.
- Risks: many booleans control parsing behavior; caller must keep diagnostics alive past the returned `ASTUnit`; exactly one source file is required.
- Study notes: useful high-level entrypoint for libTooling-like consumers, but less relevant to driver internals.
