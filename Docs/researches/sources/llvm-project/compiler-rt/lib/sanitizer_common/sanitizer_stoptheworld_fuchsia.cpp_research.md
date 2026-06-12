# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stoptheworld_fuchsia.cpp

## Purpose
Implements the Fuchsia `StopTheWorld` entry point as a callback invocation wrapper.

## Important APIs/Data Structures
- Local `Params` packages callback and argument.
- `SuspendedThreadsListFuchsia` is constructed and passed to the callback.

## Control Flow
`StopTheWorld` creates the parameter struct and a Fuchsia suspended-thread-list object, then invokes the callback directly rather than actually suspending peer threads in this file.

## Dependencies
Depends on `sanitizer_stoptheworld.h` and `sanitizer_stoptheworld_fuchsia.h` under `SANITIZER_FUCHSIA`.

## Integration Points
Provides the stop-the-world symbol for Fuchsia sanitizer runtimes. Higher-level users must tolerate the platform's limited behavior here.

## Risks
This implementation does not enumerate or suspend threads, so leak detection or stack scanning that depends on other thread stacks may have reduced precision unless handled elsewhere on Fuchsia.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Fuchsia-specific tests should assert the intended no-suspension behavior and avoid assuming register enumeration.
