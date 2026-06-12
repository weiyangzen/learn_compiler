# Research: sources/libunwind/src/ptrace/_UPT_destroy.c

## Purpose
Destroys the opaque ptrace backend state object and releases any cached ELF/unwind metadata held inside it.

## Important APIs/Data Structures
Only API is `_UPT_destroy(void *ptr)`. Important structure is `struct UPT_info`, specifically `ui->edi`.

## Control Flow
Casts the pointer, calls `invalidate_edi(&ui->edi)`, then frees the object. There is no null check or reference counting.

## Dependencies
Depends on `_UPT_internal.h` and the shared ELF cache invalidation helper.

## Integration Points
Pairs with `_UPT_create()` and completes the lifetime contract for ptrace-backed unwind state.

## Risks
Main risk is ownership misuse such as double-destroy or use-after-free.

## Test/Build Signals
Build signal is tiny; runtime signal is absence of leaks or stale cache state after ptrace sessions end.
