# Research: sources/llvm-project/llvm/include/llvm/IR/EHPersonalities.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/EHPersonalities.h`
Purpose: centralizes classification and capability queries for exception-handling personalities.

Important symbols/configuration: `EHPersonality` enumerates supported runtimes/ABIs (`GNU_*`, `MSVC_*`, `CoreCLR`, `Rust`, `Wasm_CXX`, etc.). Query helpers include `classifyEHPersonality`, `getEHPersonalityName`, `getDefaultEHPersonality`, plus inline predicates for asynchronous EH, funclet EH, scoped EH, and “no-op without invoke”. `colorEHFunclets()` computes funclet membership.

Dependencies/integration: tied to `Function`, `Value`, `Triple`, and EH CFG analysis (`BasicBlock`, `DenseMap`, `TinyPtrVector`). Used by IR/codegen passes that need EH lowering behavior or cleanup legality.

Risks: `Unknown` personalities default conservatively in some places and optimistically in others; consumers must not over-assume support. Funclet coloring is explicitly expensive.

Study notes: the inline predicates encode important ABI distinctions used by lowering passes; they are the quickest way to understand why Windows/CoreCLR EH paths diverge from Itanium-style EH.
