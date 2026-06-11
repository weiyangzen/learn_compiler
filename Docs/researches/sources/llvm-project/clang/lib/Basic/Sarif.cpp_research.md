# Research: sources/llvm-project/clang/lib/Basic/Sarif.cpp

Source group: `group-004852-1ea2a62bb738`
Grouped report: `Docs/researches/groups/group-004852-1ea2a62bb738_research.md`

## `sources/llvm-project/clang/lib/Basic/Sarif.cpp`
- Purpose: builds SARIF JSON output for diagnostics, including rules, artifacts, locations, code flows, and final document assembly.
- Important symbols: `SarifDocumentWriter::fileNameToURI`, `createPhysicalLocation`, `createRun`, `appendResult`, `endRun`, `createDocument`; helpers `percentEncodeURICharacter`, `adjustColumnPos`, `createTextRegion`, `resultLevelToStr`, `importanceToStr`.
- Configuration/data: emits SARIF with `columnKind = "unicodeCodePoints"` and fixed tool `informationUri`; `SchemaURI` / `SchemaVersion` come from the class declaration, not shown here.
- Dependencies: `SourceManager`/`SourceLocation` for file and region mapping; LLVM JSON, path utilities, UTF conversion helpers, `StringRef`, sorting.
- Integration role: bridges Clang diagnostics into SARIF-compliant JSON for external tooling, preserving file identity, ranges, thread/code flows, fingerprints, and rule metadata.
- Risks: many invariants are `assert`-guarded, so malformed ranges or invalid files fail hard in assertions; `adjustColumnPos` counts UTF-8 code points by raw buffer walking and assumes valid UTF-8 boundaries; artifact indexing is assigned by insertion order but flushed in sorted URI order.
- Study notes: `createPhysicalLocation` caches artifacts by URI, then `endRun` serializes rules/artifacts into the current run; URI generation handles UNC/Windows roots explicitly.
