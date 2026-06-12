# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stackdepot.h

## Purpose
Declares the public stack depot API for efficiently deduplicating and retrieving stack traces by compact IDs.

## Important APIs/Data Structures
- `StackDepotHandle` wraps a node pointer and ID, with use-count helpers.
- `kStackDepotMaxUseCount` defines per-platform use-count limits.
- Public functions include `StackDepotPut`, `StackDepotPut_WithHandle`, `StackDepotGet`, stats, fork locking, printing, background-thread stop, and test-only unmap.

## Control Flow
Callers store a `StackTrace` to obtain an ID or handle, then later retrieve with `StackDepotGet`. Fork-sensitive callers bracket `fork` with lock/unlock functions.

## Dependencies
Depends on `sanitizer_common.h`, internal definitions, and `sanitizer_stacktrace.h`; implementation depends on `StackDepotBase` and `StackStore`.

## Integration Points
ASan, TSan, LSan, and allocator diagnostics use stack depot IDs for allocation/free stack metadata without storing duplicate PC arrays per object.

## Risks
`StackDepotHandle::inc_use_count_unsafe` advertises unsafe semantics; callers must ensure synchronization or acceptable races. ID zero means no stack.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Tests should verify duplicate stacks produce stable IDs and that invalid/empty traces return zero.
