# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stoptheworld_win.cpp

## Purpose
Implements Windows stop-the-world by suspending threads and exposing their contexts to sanitizer callbacks.

## Important APIs/Data Structures
- `SuspendedThreadsListWindows` stores thread IDs/handles and implements thread count, ID lookup, and register/SP retrieval.
- `RunThreadArgs` carries callback and argument.
- `RunThread` performs enumeration, suspension, callback, and resume.

## Control Flow
`StopTheWorld` starts a helper thread. The helper enumerates process threads, skips itself, opens/suspends target threads, records them, invokes the callback, resumes/cleans up, and exits. Register retrieval uses Windows context APIs to fill a buffer and derive SP.

## Dependencies
Depends on Windows thread/process APIs and sanitizer Windows platform wrappers under the file's platform guards.

## Integration Points
Provides the common `StopTheWorld` interface for Windows sanitizer runtimes that need stopped-thread stack scanning.

## Risks
Thread enumeration races, access-denied handles, and context API differences by architecture can reduce coverage. Correct cleanup is required to avoid leaked handles or suspended threads.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Windows sanitizer tests should cover multi-thread suspension/resume and context/SP retrieval on supported architectures.
