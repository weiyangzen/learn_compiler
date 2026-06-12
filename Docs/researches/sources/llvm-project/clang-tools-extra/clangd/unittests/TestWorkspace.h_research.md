# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/TestWorkspace.h

## Purpose
This header declares `TestWorkspace`, a multi-file fixture for clangd unit tests. It lets tests add source files, open individual files as ASTs, and build a symbol index for the test workspace.

## Important APIs/Data Structures
The main data structure is `TestWorkspace`, containing a map of `SourceFile` objects keyed by filename. `SourceFile` stores code and whether it should be treated as a header. Public APIs are `index`, `openFile`, and `addInput`.

## Control Flow
As a declaration file, it has no runtime flow. Tests populate the workspace via `addInput`, then call `openFile` or `index`; `TestWorkspace.cpp` performs the actual translation-unit and index work.

## Dependencies
The header depends on `ParsedAST.h`, `index/Index.h`, LLVM `StringRef` and `StringMap`, plus standard optional, memory, and string types.

## Integration Points
`TestWorkspace` connects tests that need a project-like set of files to clangd's AST and index APIs. It is a higher-level fixture over `TestTU` for workspace-sensitive features.

## Risks
Its file model is intentionally small and may not represent real compilation databases, shared headers, or background-index update ordering. API changes to `ParsedAST` or `SymbolIndex` will surface here.

## Test/Build Signals
The build signal is successful inclusion and linkage with `TestWorkspace.cpp`. Runtime confidence comes from workspace tests obtaining non-null indexes and optional ASTs for known inputs.
