# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOInstrumentation.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOInstrumentation.h`
Purpose: main IR-based PGO interface header covering generation, use, ICP, memop size optimization, and metadata helpers. Key symbols: `PGOInstrumentationGenCreateVar`, `PGOInstrumentationType`, `PGOInstrumentationGen`, `PGOInstrumentationUse`, `PGOIndirectCallPromotion`, `PGOMemOPSizeOpt`, plus `setProfMetadata` and `setIrrLoopHeaderMetadata`. Dependencies: VFS, command-line support, module/function PM, IR metadata helpers. Integration: central API surface for IR PGO pipelines, including CSPGO/CTXPROF creation-before-linking requirements and profile-use file remapping. Risks/study notes: external profile filenames and remapping files are part of pass semantics; helper metadata routines are a visible contract for downstream consumers.
