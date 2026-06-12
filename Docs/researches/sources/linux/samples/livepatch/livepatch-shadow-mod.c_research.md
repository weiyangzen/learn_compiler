# Research: sources/linux/samples/livepatch/livepatch-shadow-mod.c

## Purpose

Buggy support module for livepatch shadow-variable demos, intentionally leaking one allocation per dummy object.

## Important APIs and Data Structures

Defines `struct dummy`, delayed allocation and cleanup work, `dummy_alloc()`, `dummy_free()`, `dummy_check()` marked `noinline __used` for patching, list/mutex state, and module init/exit.

## Control Flow

Init schedules allocation and cleanup delayed work. Allocation periodically creates a dummy and an extra leaked integer pointer, stores only the dummy on a global list, and reschedules. Cleanup periodically checks expiration and frees expired dummies without freeing the leaked allocation. Exit cancels work and frees remaining dummies.

## Dependencies

Depends on workqueues, jiffies/time helpers, slab allocation, lists, mutexes, and livepatch target symbol stability.

## Integration Points

Target module for `livepatch-shadow-fix1.c` and `livepatch-shadow-fix2.c`; its noinline helper functions are replaced by livepatch modules.

## Risks

It deliberately leaks memory until patched; list cleanup must hold the mutex; livepatch samples rely on function names and `struct dummy` layout matching exactly.

## Test and Build Signals

Build with livepatch samples. Runtime signals are periodic dummy allocation/cleanup logs, kmemleak-like leak behavior before fixes, and changed logs after applying fix modules.
