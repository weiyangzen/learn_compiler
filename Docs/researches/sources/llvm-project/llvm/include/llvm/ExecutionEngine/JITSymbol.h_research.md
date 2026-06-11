# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITSymbol.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITSymbol.h`
This is the legacy ExecutionEngine/ORC symbol abstraction layer: it defines `JITTargetAddress`, address/pointer conversion helpers, `JITSymbolFlags`, `ARMJITSymbolFlags`, eager symbol carrier `JITEvaluatedSymbol`, lazy/error-bearing `JITSymbol`, and resolver interfaces `JITSymbolResolver` / `LegacyJITSymbolResolver`. Dependencies span LLVM support ADTs, `Error`, `FunctionExtras`, and object/IR forward declarations; integration-wise it bridges old MCJIT/RuntimeDyld style lookups with newer ORC types and carries target flags, weak/common/exported/callable semantics, and lazy materialization. Risks and study notes: `JITSymbol` manually manages a union of `Error` and cached address, move/destructor correctness matters; `getAddress` mutates state and assumes non-zero materialization; and several APIs are legacy compatibility surfaces rather than modern ORC-first design.
