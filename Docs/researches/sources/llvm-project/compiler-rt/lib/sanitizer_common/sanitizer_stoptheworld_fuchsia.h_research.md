# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stoptheworld_fuchsia.h

## Purpose
Declares the Fuchsia suspended-thread list type for the stop-the-world interface.

## Important APIs/Data Structures
- `SuspendedThreadsListFuchsia final` derives from `SuspendedThreadsList` without adding methods.

## Control Flow
No behavior is implemented in this header; it supplies the platform type used by the Fuchsia `.cpp` implementation.

## Dependencies
Depends on `sanitizer_stoptheworld.h` and Fuchsia platform build guards.

## Integration Points
Used by Fuchsia `StopTheWorld` to pass a platform-specific empty/specialized list to callbacks.

## Risks
Because it does not override register or thread-count methods, callbacks that expect usable thread data would hit base `UNIMPLEMENTED` unless Fuchsia semantics avoid those calls.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Fuchsia leak-checking tests should confirm whether callbacks are expected to run with an empty or non-inspectable thread list.
