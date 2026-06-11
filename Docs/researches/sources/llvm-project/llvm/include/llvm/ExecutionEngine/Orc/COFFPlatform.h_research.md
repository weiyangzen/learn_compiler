# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/COFFPlatform.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/COFFPlatform.h`
Declares the ORC `COFFPlatform`, which mediates COFF runtime/bootstrap behavior, per-`JITDylib` initialization/teardown, dependency tracking, object-section registration, and runtime support function wiring. Important surfaces are the two `Create` overloads, `LoadDynamicLibrary` callback type, nested `COFFPlatformPlugin`, bootstrap state `JDBootstrapState`, runtime callbacks like `rt_pushInitializers` / `rt_lookupSymbol`, and maps tying `JITDylib` objects to executor header addresses; dependencies span `Core.h`, `ExecutionUtils.h`, `ExecutorProcessControl.h`, `ObjectLinkingLayer.h`, `COFFVCRuntimeSupport.h`, futures/threads, and shared executor-address types. Risks: high statefulness and concurrency, bootstrap sequencing is complex, platform correctness depends on runtime archive contents and alias wiring, and section/header bookkeeping must stay synchronized with executor-side runtime functions.
