# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoopIdiomRecognition.h

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoopIdiomRecognition.h`
- Purpose: declares the new-pass-manager loop pass wrapper `HexagonLoopIdiomRecognitionPass`.
- Important symbols: `OptionalPassInfoMixin<HexagonLoopIdiomRecognitionPass>`, `run(Loop&, LoopAnalysisManager&, LoopStandardAnalysisResults&, LPMUpdater&)`.
- Dependencies: `PassManager.h` and `LoopPassManager.h`.
- Integration role: provides the NPM entry point matching the legacy implementation in the `.cpp`.
- Risks: header is intentionally thin; all semantics live in the implementation.
- Study notes: use this as the API surface only; all interesting behavior is in `HexagonLoopIdiomRecognition.cpp`.
