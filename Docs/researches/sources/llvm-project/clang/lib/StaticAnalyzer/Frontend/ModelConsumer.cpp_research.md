# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/ModelConsumer.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/ModelConsumer.cpp`
Purpose: parses model files and records top-level function bodies by function name. Important symbols: `ModelConsumer::HandleTopLevelDecl` and internal `Bodies` map keyed by `func->getName()`. Dependencies/integration: used by `ParseModelFileAction`/`ModelInjector` to populate synthetic bodies for later analyzer consumption via `CodeInjector`. Risks/study notes: only `FunctionDecl`s with bodies are collected, and the key is just the unqualified name, so overload/name-collision concerns are consistent with the FIXME in `ModelInjector`.
