# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/RedirectionManager.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/RedirectionManager.h`
Purpose: provides the abstraction for runtime redirection of one symbol call target to another, plus a materialization-unit wrapper for redirectable symbols. Important symbols/config: `RedirectionManager::redirect`, `RedirectableSymbolManager::createRedirectableSymbols`, `emitRedirectableSymbols`, and `RedirectableMaterializationUnit` are the core extension points. Dependencies/integration: this is pure ORC-layer glue over `SymbolMap`, `ExecutorSymbolDef`, and `MaterializationResponsibility`. Risks/study notes: flag propagation is derived from `ExecutorSymbolDef::getFlags`, and `discard` mutates `InitialDests`; concrete managers must make symbol creation and redirection semantics match ORC symbol ownership rules.
