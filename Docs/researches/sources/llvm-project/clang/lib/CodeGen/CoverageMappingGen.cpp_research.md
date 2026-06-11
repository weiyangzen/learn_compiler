# Research: sources/llvm-project/clang/lib/CodeGen/CoverageMappingGen.cpp

Source group: `group-004890-2e51079731e8`
Grouped report: `Docs/researches/groups/group-004890-2e51079731e8_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CoverageMappingGen.cpp`
- Purpose: generates instrumentation-based source coverage mappings, including normal regions, gap/skipped/expansion regions, branch regions, and MC/DC decision metadata.
- Important symbols/configuration:
  - Global options: `EnableSingleByteCoverage`, `EmptyLineCommentCoverage`, `llvm::coverage::SystemHeadersCoverage`, and `#define COVMAP_V3`.
  - `CoverageSourceInfo` hooks the preprocessor/comment/empty-line pipeline to collect skipped ranges and token adjacency.
  - `SourceMappingRegion` is the in-memory region model; it carries counters, optional false-counter, skipped/gap flags, and optional MC/DC params.
  - `CoverageMappingBuilder` is the shared location/file-ID/region serialization engine.
  - `CounterCoverageMappingBuilder` is the main AST visitor that turns `CounterMap` + AST structure into `SourceRegions`.
  - `MCDCCoverageBuilder` assigns MC/DC condition IDs, tracks decision nesting, and converts eligible logical-expression trees into branch/decision metadata.
  - `CoverageMappingModuleGen::{emitFunctionMappingRecord,addFunctionMappingRecord,emit}` serializes per-function records and TU-level coverage filename tables into LLVM globals/sections.
- Dependencies/configuration:
  - Tied to `CodeGenFunction`, `CodeGenPGO`, Clang AST/lexer/source manager, and LLVM coverage/profile writer-reader APIs.
  - Serialization uses `CoverageMappingWriter`, `CoverageFilenamesSectionWriter`, `RawCoverageMappingReader`, and `InstrProfData.inc`-driven record layouts/section names.
  - File attribution, macro expansion handling, and system-header suppression all rely on `SourceManager` and spelling/expansion location logic.
- Integration role:
  - This is the codegen-side bridge from PGO/instrumentation counters to the binary coverage map consumed by `llvm-cov` tooling.
  - Per-function visitors emit encoded coverage mapping blobs; module code later emits `__covrec_*`, coverage map sections, and unused-name arrays into the object file.
  - MC/DC support integrates with `MCDC::State` so the same structural analysis drives both instrumentation and mapping metadata.
- Risks:
  - Source-location handling is subtle: macros, scratch space, included files, and system headers all mutate start/end locations; wrong normalization would misattribute regions.
  - Single-byte coverage mode changes counter algebra by materializing extra counters instead of subtraction expressions; callers must preserve the `MapToExpand` substitution logic.
  - Large `switch` or complex boolean expressions are explicitly called out as performance-sensitive; simplification is deferred in some cases.
  - MC/DC decisions can be canceled when test-vector count exceeds `MCDCMaxTVs`, and the code must roll branch regions back from MC/DC-specific metadata to plain branch coverage.
  - Branch regions are intentionally not split across nested files/macros, unlike normal regions; that keeps condition-to-branch correspondence but can complicate region geometry.
- Study notes:
  - Read the pipeline in order: `VisitDecl` -> build `SourceRegions` -> `gatherFileIDs` -> `emitExpansionRegions` -> `emitSourceRegions` -> `gatherSkippedRegions` -> serialize.
  - The loop/if/switch visitors are where counter semantics live; location helpers mostly exist to keep region shapes valid across macros/includes.
  - The `dump` helper is useful as a mental model for final region kinds and encoded counter payloads.
