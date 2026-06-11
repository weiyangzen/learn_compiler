# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ContainerModeling.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ContainerModeling.cpp`
- Purpose: modeling checker for STL/container-like mutation semantics, especially begin/end symbols and iterator invalidation/rebinding rules.
- Important symbols: `ContainerModeling` handles `check::PostCall`, `check::LiveSymbols`, `check::DeadSymbols`; call dispatch is split across `NoIterParamFunctions`, `OneIterParamFunctions`, `TwoIterParamFunctions`; helper APIs such as `createContainerBegin/End`, `invalidateIteratorPositions`, `reassignAllIteratorPositions`, `rebaseSymbolInIteratorPositionsIf`.
- Dependencies: tightly coupled to local `Iterator.h` state traits and helpers (`ContainerMap`, iterator position maps, `compare`, `assumeNoOverflow`, `setIteratorPosition`, `getContainerData`). Uses dynamic type info to classify container capabilities.
- Integration role: tracks symbolic begin/end offsets per container region, updates them on calls like `push_back`, `erase`, move assignment, and emits `NoteTag`s so downstream iterator bug reports can explain container mutations.
- Risks: classification heuristics are structural (`hasSubscriptOperator`, `push_front/pop_front`, `push_back/pop_back`) rather than container-type specific, so unusual container APIs may be mis-modeled. Many operations require existing symbolic begin/end data; otherwise modeling becomes partial. Move/erase logic depends on symbolic arithmetic and comparison simplification.
- Study notes: `shouldRegisterContainerModeling()` hard-requires C++ and analyzer option `aggressive-binary-operation-simplification=true`; the state printer is implemented for debug dumps; begin/end detection is name-based with `ends_with_insensitive("begin"/"end")`.
