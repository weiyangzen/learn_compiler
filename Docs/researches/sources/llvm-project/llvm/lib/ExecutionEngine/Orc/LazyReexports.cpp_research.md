# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LazyReexports.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LazyReexports.cpp`
Implements lazy reexport mechanics end-to-end: `LazyCallThroughManager` owns trampolines and notifier callbacks, `LazyReexportsMaterializationUnit` turns requested aliases into redirectable stubs initialized to call-through trampolines, and `LazyReexportsManager` emits reentry trampolines then rewrites them to direct targets on first call. Important dependencies are `RedirectableSymbolManager`, reentry-trampoline emission, session async lookups, and executor dispatch handler registration for `__orc_rt_resolve_tag`; the `SimpleLazyReexportsSpeculator` adds optional speculative lookups driven by idle tasks. Integration role is ORC’s lazy symbol facade; risks are the amount of state keyed by trampoline address/resource key, plus correctness sensitivity around first-call races and listener/resource-transfer bookkeeping.
