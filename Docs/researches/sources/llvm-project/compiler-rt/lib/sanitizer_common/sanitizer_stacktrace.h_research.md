# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stacktrace.h

## Purpose
Declares sanitizer stack trace representations and architecture-aware helpers for collecting and printing backtraces.

## Important APIs/Data Structures
- `StackTrace` is a non-owning PC array with size and tag.
- `BufferedStackTrace` owns a fixed `kStackTraceMax` buffer and top-frame BP.
- Tag constants classify allocation/deallocation/custom stacks.
- Macros expose current/caller PC, BP, and SP helpers.
- `IsValidFrame` checks stack-frame bounds.

## Control Flow
Callers initialize or unwind into `BufferedStackTrace`, then print through libc-dependent symbolization. `WillUseFastUnwind` chooses fast vs slow availability based on platform macros. PC adjustment helpers map return addresses to call-site addresses with per-architecture instruction-size rules.

## Dependencies
Depends on sanitizer common types, platform macros, and runtime-provided fast/slow unwind implementations.

## Integration Points
Stack depot, reports, symbolizer interfaces, allocator metadata, and sanitizer diagnostics all use this type.

## Risks
Instruction-size assumptions are architecture-specific. `kStackTraceMax` truncates long traces. Slow unwind is unavailable on Apple in this configuration, and fast unwind is disabled on some targets.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Architecture-specific unwind tests should validate frame count, top PC, previous-instruction adjustment, and max-depth behavior.
