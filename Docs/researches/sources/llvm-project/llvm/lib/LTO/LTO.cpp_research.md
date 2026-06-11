# Research: sources/llvm-project/llvm/lib/LTO/LTO.cpp

Source group: `group-006354-9f960ea6dc81`
Grouped report: `Docs/researches/groups/group-006354-9f960ea6dc81_research.md`

## `sources/llvm-project/llvm/lib/LTO/LTO.cpp`
- Purpose: orchestrates end-to-end LTO/ThinLTO linking: input ingestion, symbol resolution, summary/index manipulation, internalization/promotion, import/export planning, caching, and backend dispatch.
- Key symbols: cache-key builders `computeLTOCacheKey`/`recomputeLTOCacheKey`; symbol-resolution transforms `thinLTOResolvePrevailingInIndex` and `thinLTOInternalizeAndPromoteInIndex`; `InputFile::create`; `LTO::add`, `addModule`, `addRegularLTO`, `addThinLTO`, `run`, `runRegularLTO`, `runThinLTO`; backend classes `InProcessThinBackend`, `FirstRoundThinBackend`, `SecondRoundThinBackend`, `WriteIndexesThinBackend`, `OutOfProcessThinBackend`.
- Dependencies/integration: deeply tied to `ModuleSummaryIndex`, `FunctionImporter`, whole-program devirt, MemProf context disambiguation, cache/file-stream APIs, thread pools, JSON, remarks, and `backend()` from `LTOBackend.cpp`. It is the control plane above the actual optimization/codegen layer.
- Risks/study notes: cache correctness depends on many hashed config fields, but the file itself notes incomplete hashing (`FIXME`). The code contains several conservative fallbacks for correctness, e.g. forcing symbols external on IR-name mismatches and preserving order for linked-objects emission. Two-round ThinLTO adds extra IR/CG cache coordination and temporary-file lifecycle complexity.
