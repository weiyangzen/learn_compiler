# Research: sources/llvm-project/llvm/lib/Support/DebugCounter.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/DebugCounter.cpp`
- Purpose: implements named debug counters with interval/chunk syntax to selectively enable/skip events.
- Important symbols/config: `DebugCounter`, `DebugCounterOwner`, custom `DebugCounterList`, CLI options `debug-counter`, `print-debug-counter`, `print-debug-counter-queries`, `debug-counter-break-on-last`, `handleCounterIncrement`, `shouldExecuteImpl`.
- Dependencies: `CommandLine`, `ManagedStatic`, `Format`, `DebugOptions.h`.
- Integration role: lets passes/infrastructure gate specific repeated actions for debugging and bisection.
- Risks: malformed CLI syntax may print errors and `exit(1)`; global singleton state persists until shutdown; break-on-last deliberately triggers `LLVM_BUILTIN_DEBUGTRAP`.
- Study notes: intervals are parsed with `:` separators; printing support is custom because `cl::list` doesn’t naturally expose dynamic per-counter pseudo-options.
