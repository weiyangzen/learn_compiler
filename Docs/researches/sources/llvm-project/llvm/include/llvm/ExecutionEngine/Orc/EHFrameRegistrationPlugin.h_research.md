# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EHFrameRegistrationPlugin.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EHFrameRegistrationPlugin.h`
Adds a `LinkGraphLinkingLayer::Plugin` that inserts allocation actions for registering and deregistering `.eh_frame` data when no native `Platform` handles it. Important pieces are `Create`, `modifyPassConfig`, and the two executor callback addresses; dependencies are link-graph linking APIs and ORC session types. Integration role is exception/unwind support for JIT’d code, and the main risk is pass-order/callback correctness because unwind metadata must track allocation lifetime exactly.
