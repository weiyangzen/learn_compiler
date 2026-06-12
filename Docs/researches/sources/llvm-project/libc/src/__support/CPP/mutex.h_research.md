# Research: sources/llvm-project/libc/src/__support/CPP/mutex.h

## Purpose
Provides a minimal RAII lock guard and adopt-lock tag.

## Important APIs/Data Structures
Defines `adopt_lock_t`, `adopt_lock`, and `lock_guard<MutexType>` with constructors that lock or adopt an existing lock and a destructor that unlocks.

## Control Flow
Normal construction calls `mutex.lock()`, adopt construction skips locking, and destruction calls `mutex.unlock()`. Copying is disabled.

## Dependencies
Depends only on libc config macros.

## Integration Points
Used with libc mutex-like types where `<mutex>` is unavailable.

## Risks
Assumes the mutex object outlives the guard and has `lock`/`unlock`. Adopt mode can unlock an unheld mutex if misused.

## Test/Build Signals
CMake target `mutex`; tests should verify construction/destruction calls with a fake mutex.
