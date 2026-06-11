# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/MachOPlatform.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/MachOPlatform.h`
- Purpose: Mach-O `Platform` implementation that mediates JITDylib lifecycle, ORC runtime integration, Mach-O headers, initializers, EH/TLV/ObjC runtime registration, and platform aliases.
- Important symbols: `MachOJITDylibDepInfo`, `MachOExecutorSymbolFlags`, `HeaderOptions` and nested types, `Create` overloads, `setupJITDylib` / `teardownJITDylib`, `standardPlatformAliases`, internal `MachOPlatformPlugin`, `SimpleMachOHeaderMU`, and many cached runtime function addresses.
- Dependencies / integration: deeply integrated with `ExecutionSession`, `ExecutorProcessControl`, `ObjectLinkingLayer`, Mach-O object synthesis, ORC runtime generators, and JITDylib/resource lifecycle. This is the main platform layer for running Mach-O JIT’d code correctly.
- Risks / study notes: large mutable state maps JITDylibs to headers/pthread keys/init symbols; bootstrap phase handling is especially delicate. Many behaviors depend on runtime symbol availability and alias setup, which the comments call out as caller responsibilities.
