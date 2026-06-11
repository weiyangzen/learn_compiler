# Research: sources/llvm-project/llvm/lib/Support/Debug.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/Debug.cpp`
- Purpose: runtime support behind `LLVM_DEBUG`, `-debug`, `-debug-only`, and buffered debug logging.
- Important symbols/config: global `DebugFlag`, `CurrentDebugType`, `isCurrentDebugType`, `setCurrentDebugType(s)`, `dbgs()`, `printDebugLog()`, `EnableDebugBuffering`, CLI options `debug`, `debug-buffer-size`, `debug-only`.
- Dependencies: `CommandLine`, `ManagedStatic`, `Signals`, `circular_raw_ostream`, `DebugOptions.h`.
- Integration role: enables selective debug output in assertion-enabled builds and exports no-op-compatible symbols even when LLVM itself is built with `NDEBUG`.
- Risks: most functionality is compiled out under `NDEBUG`; debug-type levels support opt-out semantics (`type:0`) that are easy to misread; buffered logging depends on global flags at stream construction time.
- Study notes: `parseDebugType` accepts `name[:level]`; `dbgs()` becomes a circular buffer only when buffering is enabled and `DebugFlag` is set.
