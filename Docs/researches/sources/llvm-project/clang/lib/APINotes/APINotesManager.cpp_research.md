# Research: sources/llvm-project/clang/lib/APINotes/APINotesManager.cpp

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/lib/APINotes/APINotesManager.cpp`
- Purpose: implements discovery, compilation, loading, caching, and lookup of API notes files from source `.apinotes` inputs.
- Important symbols/flow: `APINotesManager` ctor/dtor, `loadAPINotes` overloads (from file or buffer), `findAPINotesFile`, `loadFrameworkAPINotes`, `getCurrentModuleAPINotes`, `loadCurrentModuleAPINotes`, `findAPINotes`; uses `Readers` cache and `CurrentModuleReaders`.
- Dependencies: `APINotesReader`, YAML compiler, diagnostics, `FileManager`, `SourceManager`, `Module`, path utilities, `Statistic`.
- Integration role: runtime loader between source locations/modules and available API notes metadata, including framework/public/private header conventions.
- Risks/study notes: current implementation recompiles source API notes to binary in memory before immediately deserializing; comments call this inefficient. Search/caching logic is path-sensitive and handles framework/private-module naming heuristics, so incorrect directory layout or naming can silently suppress metadata except for diagnostics in some cases.
