# Research: sources/llvm-project/llvm/include/llvm-c/Orc.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/Orc.h`
- Purpose: the main C binding surface for ORC v2 JIT infrastructure.
- Important symbols/config: a large graph of opaque refs for execution sessions, symbol pools, JITDylibs, materialization units/responsibilities, resource trackers, thread-safe contexts/modules, object/IR transform layers, stubs/call-through managers, and dump utilities. Key structs encode symbol flags/maps/search orders and dependency graphs. Core APIs cover lookup, symbol interning/refcounting, JITDylib creation and definition, custom definition generators, custom materialization units, resource tracking, thread-safe module/context management, target-machine builder detection, layer emission/transforms, and dump-object helpers.
- Dependencies/integration: depends on `Error.h`, `TargetMachine.h`, `Types.h`; `LLJIT.h` and `OrcEE.h` are thinner layers on top of this substrate.
- Risks/study notes: this header is ownership-heavy and callback-heavy. Many functions transfer ownership of arrays, symbol entries, modules, or buffers; refcount discipline for `LLVMOrcSymbolStringPoolEntryRef` and `LLVMOrcResourceTrackerRef` is easy to get wrong. Comments repeatedly mark parts of the API as experimental and likely to change.
