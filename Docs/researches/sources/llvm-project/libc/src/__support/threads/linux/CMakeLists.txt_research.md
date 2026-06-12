# Research: sources/llvm-project/libc/src/__support/threads/linux/CMakeLists.txt

## Purpose
Defines Linux-specific threading support targets for futex words, futex wrappers, thread creation, call-once, and barriers.

## Important APIs/Data Structures
Targets include `futex_word_type`, `futex_utils`, `thread`, `callonce`, and `barrier`.

## Control Flow
The file registers the futex word header first, returns early if OS utilities are missing, then creates the futex wrapper. It builds `thread.cpp` with high optimization and frame-pointer preservation, registers callonce headers, and builds the barrier object target.

## Dependencies
Depends on Linux syscall headers, OS utility targets, mmap wrappers, errno/fcntl/mman macros, thread common headers, and condition-variable/mutex targets.

## Integration Points
Consumed by the parent threads CMake file to provide platform implementations for generic thread APIs.

## Risks
`thread.cpp` requires `-fno-omit-frame-pointer` for stack argument discovery; removing that option can break startup. Missing OSUtil suppresses Linux thread support.

## Test/Build Signals
Linux full-build configurations should verify all five targets exist. Runtime signals include successful thread creation/join, callonce contention, futex wait/wake, and barrier synchronization.
