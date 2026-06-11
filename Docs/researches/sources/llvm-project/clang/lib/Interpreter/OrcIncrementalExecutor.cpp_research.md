# Research: sources/llvm-project/clang/lib/Interpreter/OrcIncrementalExecutor.cpp

Source group: `group-004945-7cf63b13829a`
Grouped report: `Docs/researches/groups/group-004945-7cf63b13829a_research.md`

## `sources/llvm-project/clang/lib/Interpreter/OrcIncrementalExecutor.cpp`
- Purpose: ORC-based incremental executor implementation for Clang interpreter modules. It owns an `llvm::orc::LLJIT`, adds/removes IR modules, runs ctors/dtors, resolves symbols, and loads extra DSOs.
- Important symbols/configuration: `ResourceTrackers` map each `PartialTranslationUnit` to an ORC resource tracker; `getSymbolAddress` searches `MainJITDylib`, platform JIT dylib, then process symbols; `linkComponents()` forces debugger-support runtime symbols to link in.
- Dependencies/integration: consumes `PartialTranslationUnit::TheModule`, `LLJITBuilder`, and ORC execution/session APIs. `cleanUp()` delegates to `deinitialize`, so module teardown is expected to run through ORC global destructor support.
- Risks/study notes: `removeModule` uses `ResourceTrackers[&PTU]`, which default-inserts a null tracker on misses; dynamic libraries are added to the process-symbols JITDylib globally rather than isolated per library.
