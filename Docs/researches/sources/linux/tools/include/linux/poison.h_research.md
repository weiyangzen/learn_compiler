# Research: sources/linux/tools/include/linux/poison.h

## Purpose

`poison.h` centralizes sentinel pointer and byte patterns used to make invalid object states fail loudly in Linux-style code. In the tools tree it provides compatibility constants for list, timer, page, slab, journal, DMA pool, ATM, mutex, and key-debug poisoning.

## Important APIs/Data Structures

The important constants are `POISON_POINTER_DELTA`, `LIST_POISON1`, `LIST_POISON2`, `TIMER_ENTRY_STATIC`, `PAGE_POISON`, `TAIL_MAPPING`, `SLUB_RED_INACTIVE`, `SLUB_RED_ACTIVE`, `POISON_INUSE`, `POISON_FREE`, `POISON_END`, `POOL_POISON_FREED`, `POOL_POISON_ALLOCATED`, `MUTEX_DEBUG_INIT`, `MUTEX_DEBUG_FREE`, and `KEY_DESTROY`. In C++ builds list poisons are `NULL`; in C builds they are deliberately invalid low pointers offset by `POISON_POINTER_DELTA`.

## Control Flow

The only control is preprocessor selection. `CONFIG_ILLEGAL_POINTER_VALUE` changes the poison pointer base, and `__cplusplus` avoids non-null poison pointers for C++ consumers.

## Dependencies

The header relies on `_AC()` if `CONFIG_ILLEGAL_POINTER_VALUE` is defined, but otherwise has no include dependency. Consumers usually combine it with list, slab, or debug code that interprets these values.

## Integration Points

It integrates with tools code copied from kernel subsystems that expects poison constants to exist. These values also make memory dumps and assertions recognizable when host-side tests exercise Linux data structures.

## Risks

Poison values are diagnostic conventions, not memory-safety mechanisms. C++ null substitutions change behavior from faulting poison pointers to null pointers. Host processes with unusual address mappings could make low poison addresses less reliably faulting.

## Test/Build Signals

Build signals are headers compiling in C and C++ modes. Runtime signals are tests that detect use-after-free or uninitialized-list paths by observing poisoned values or expected crashes/assertions when diagnostic code dereferences invalid list pointers.
