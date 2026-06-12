# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stoptheworld_mac.cpp

## Purpose
Implements Apple stop-the-world using Mach task thread enumeration and `thread_suspend`/`thread_resume`.

## Important APIs/Data Structures
- `SuspendedThreadInfo` stores Mach thread port and stable thread ID.
- `SuspendedThreadsListMac` stores suspended threads and retrieves Mach thread state/SP.
- `RunThreadArgs` passes callback and user argument to a helper thread.

## Control Flow
`StopTheWorld` starts a helper thread and joins it. The helper calls `task_threads`, skips itself, suspends each other thread, appends it to the list, invokes the callback, then resumes all suspended threads. Register retrieval uses architecture-specific Mach thread state flavor and subtracts the 128-byte redzone on 64-bit.

## Dependencies
Depends on Mach task/thread APIs, pthread-compatible sanitizer thread helpers, and x86_64/aarch64/i386 thread state structs.

## Integration Points
Apple LeakSanitizer and related stack scanning code use this interface for stopped-thread registers and stack pointers.

## Risks
Thread enumeration and suspension are race-prone if threads appear/disappear. Failure to resume every suspended Mach thread would hang the process. SP extraction depends on architecture-specific field names and Darwin variants.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Apple tests should run on x86_64 and arm64, verify all non-helper threads resume, and validate SP/register capture.
