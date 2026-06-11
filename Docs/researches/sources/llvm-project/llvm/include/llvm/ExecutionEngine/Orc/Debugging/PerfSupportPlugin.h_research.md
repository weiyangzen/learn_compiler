# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Debugging/PerfSupportPlugin.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Debugging/PerfSupportPlugin.h`
Declares `PerfSupportPlugin`, an `ObjectLinkingLayer::Plugin` that emits Linux `jitdump` records for perf, including code-load and optionally debug/unwind data. Dependencies are shared perf structs, ORC core/object-linking, EPC, and a few executor callback addresses; integration role is runtime profiling visibility for JIT code. Risks are mainly runtime overhead and correct coordination with executor-side registration functions, plus atomic `CodeIndex` uniqueness across concurrent materializations.
