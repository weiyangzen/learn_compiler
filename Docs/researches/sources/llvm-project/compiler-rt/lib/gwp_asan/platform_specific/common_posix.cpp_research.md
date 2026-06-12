# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/common_posix.cpp

## Purpose
This file provides the POSIX implementation of GWP-ASan's current-thread ID hook.

## Important APIs/Data Structures
It implements `gwp_asan::getThreadID()`, returning `syscall(SYS_gettid)` when available or `kInvalidThreadID` otherwise.

## Control Flow
The function uses a compile-time `SYS_gettid` check to choose syscall-based thread IDs or the invalid sentinel.

## Dependencies
It depends on `common.h`, `<sys/syscall.h>`, and `<unistd.h>`.

## Integration Points
Allocation/deallocation metadata and crash-report headers use this function to identify allocating, deallocating, and crashing threads.

## Risks
Platforms without `SYS_gettid` lose thread attribution. Direct syscall usage is Linux-oriented despite being in the POSIX platform area.

## Test/Build Signals
Backtrace and crash-report tests indirectly validate that thread ID formatting handles valid or invalid IDs.
