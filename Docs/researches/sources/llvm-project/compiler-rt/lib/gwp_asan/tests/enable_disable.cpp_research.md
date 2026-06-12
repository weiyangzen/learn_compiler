# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/enable_disable.cpp

## Purpose
This file tests allocator disabling/enabling behavior around fork and cross-thread re-enable scenarios.

## Important APIs/Data Structures
Uses `DefaultGuardedPoolAllocatorDeathTest`, `DefaultGuardedPoolAllocator`, `GPA.disable`, `GPA.enable`, `GPA.allocate`, `GPA.deallocate`, pthread synchronization primitives, `fork`, `waitpid`, `alarm`, and helper thread `enableMalloc`.

## Control Flow
The fork death test verifies child and parent can allocate after normal fork, then expects a disabled allocator plus fork to stall and die under alarm. The threaded test starts a helper thread, disables the allocator, forks, and relies on the helper to re-enable so the child can allocate.

## Dependencies
Depends on `tests/harness.h`, POSIX process/thread APIs, and standard C memory functions.

## Integration Points
Validates POSIX `pthread_atfork` hooks installed by `GuardedPoolAllocator::installAtFork` and public disable/enable APIs used by Android/libmemunreachable-style integrations.

## Risks
Fork/death behavior is timing-sensitive and POSIX-specific. The tests rely on alarm and thread scheduling to expose lock behavior.

## Test/Build Signals
Passing tests indicate allocator locks are acquired/released correctly around fork and can be released by a separate thread as intended.
