# Research: sources/llvm-project/clang-tools-extra/clangd/Headers.h

## Purpose
This header defines clangd's include-related data model: literal or resolved header candidates, direct inclusions, transitive include graph nodes, collected include structure, and the include insertion helper used by diagnostics and code actions.

## Important APIs/data structures
- `HeaderFilter` is a list of path predicates used for include policy decisions.
- `HeaderFile` represents either a verbatim include spelling or an absolute path.
- `SymbolInclude` captures a symbol-provided header and supported include directives.
- `Inclusion` records one main-file include directive with spelling, resolved path, source offset/line, file kind, directive kind, and optional `HeaderID`.
- `IncludeGraphNode` and `IncludeGraph` summarize source files and direct include URIs/digests for indexing.
- `IncludeStructure` stores direct main-file includes, include children, stdlib header mappings, canonical search paths, real paths, and lookup maps.
- `IncludeInserter` computes whether/how to add a new include and returns `TextEdit`s.

## Control flow
Parsing code creates an `IncludeStructure` and calls `collect()` with a compiler instance, which installs preprocessor callbacks. Later consumers query main-file includes by spelling, transitive include depths, file IDs, or all headers. Include-fix code creates an `IncludeInserter`, registers existing inclusions, checks insertion eligibility, calculates a quoted/angled spelling, and asks for an insertion edit.

## Dependencies
The header depends on clangd protocol/source/index/path types, clang `FileEntry`, token kinds, formatting style, compiler/preprocessor/header-search APIs, clang tooling header insertion and standard library models, LLVM ADTs, unique filesystem IDs, and optional/string containers.

## Integration points
`IncludeStructure` is attached to parsed AST and preamble state. Include cleaner uses the direct includes, header IDs, search paths, and stdlib mappings. Hover uses include data for include-line hovers and provider information. Include fixer and missing-include diagnostics use `HeaderFile`, ranked symbol includes, and `IncludeInserter`.

## Risks
`Inclusion::HeaderID` is optional because includes may be unresolved, so consumers must handle missing IDs. `IncludeGraph` can contain cycles, self-edges, and multi-edges by contract. `IncludeStructure` string references in graph nodes require the owning map to remain self-contained. Filter ordering and path style normalization affect whether headers are quoted, angled, ignored, or detected as already included.

## Test/build signals
Compile signals include changes to clang PP callback types, tooling include APIs, `FileEntry` identity APIs, and standard library header modeling. Tests should validate equality/printing of `Inclusion`, `DenseMapInfo<HeaderID>`, flag bit operators, and insertion behavior under both header-search and no-header-search modes.
