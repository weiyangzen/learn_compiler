# Research: sources/llvm-project/clang-tools-extra/clangd/HeaderSourceSwitch.h

## Purpose
This header declares clangd's header/source counterpart inference API. It exposes both a lightweight filename heuristic and a richer AST/index heuristic, plus a helper for tests to inspect local indexable declarations.

## Important APIs/data structures
- `getCorrespondingHeaderOrSource(PathRef, vfs::FileSystem)` returns an optional counterpart based only on filename and filesystem existence.
- `getCorrespondingHeaderOrSource(PathRef, ParsedAST&, const SymbolIndex*)` returns an optional counterpart using declarations in the AST and symbol index locations.
- `getIndexableLocalDecls(ParsedAST&)` returns main-file declarations that can be mapped to symbol IDs.

## Control flow
Callers choose the cheap VFS overload when only a file path is available, and the AST/index overload when semantic information is available. Both return `std::nullopt` if no confident counterpart is found.

## Dependencies
The header depends on `ParsedAST.h`, optional, clangd `Path` types from included headers, LLVM VFS intrusive pointers through the declaration, and `SymbolIndex` from `ParsedAST` dependencies.

## Integration points
The API is used by clangd features implementing editor commands to jump between headers and implementation files. The test-exposed declaration collector is an integration point for unit tests around symbol-based switching.

## Risks
The header intentionally provides no combined policy for trying semantic then filename fallback; callers must compose behavior appropriately. Passing `nullptr` for the index to the AST overload currently disables semantic inference. Return values are paths, not edits or LSP locations, so callers must handle URI conversion and client-facing errors.

## Test/build signals
Header compile signals come from `ParsedAST`, `Path`, and VFS type changes. Behavioral tests should validate optional results and that the helper returns only declarations suitable for index lookup.
