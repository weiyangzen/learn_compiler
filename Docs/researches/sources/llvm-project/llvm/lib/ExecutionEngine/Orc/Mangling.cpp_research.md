# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Mangling.cpp

Source group: `group-006336-c53b5633a1e4`
Grouped report: `Docs/researches/groups/group-006336-c53b5633a1e4_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Mangling.cpp`
- Purpose: name mangling and IR-to-symbol-table mapping utilities for ORC.
- Important symbols/config: `MangleAndInterner` mangles via `Mangler::getNameWithPrefix` and interns into the session; `IRSymbolMapper::add` filters IR globals and populates `SymbolFlagsMap` plus optional `SymbolNameToDefinitionMap`.
- Dependencies: `ExecutionSession`, `DataLayout`, LLVM IR `GlobalValue`/`GlobalVariable`, `JITSymbolFlags::fromGlobalValue`.
- Integration role: converts LLVM IR global definitions into ORC symbol identities before materialization, including emulated TLS support.
- Risks: emulated TLS handling only triggers when `ManglingOptions::EmulatedTLS` is set; thread-local globals may yield both `__emutls_v.*` and `__emutls_t.*`; zero-initializer checks are intentionally narrow and rely on IR constant kinds.
- Study notes: the main branch split is “ordinary symbol” vs “emulated TLS symbol family”; this is small but foundational for correct ORC symbol naming.
