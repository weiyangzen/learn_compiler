# Research: sources/gcc/libiberty/xatexit.c

## Purpose
Provides an `atexit`-like registration facility without a small fixed handler limit, paired with libiberty's custom `xexit` routine.

## Important APIs/Data Structures
Public API: `int xatexit (void (*fn) (void))`. Important internals are `struct xatexit`, the static first chunk `xatexit_first`, the stack head `xatexit_head`, and the private cleanup function `xatexit_cleanup`. The file also writes to the external hook `void (*_xexit_cleanup)(void)`.

## Control Flow
On the first registration, `xatexit` installs `xatexit_cleanup` into `_xexit_cleanup` so `xexit` will know what to call. It stores function pointers in fixed-size chunks of `XATEXIT_SIZE` entries, allocating and linking a new chunk when the current head fills. `xatexit_cleanup` walks the chunk stack in LIFO order and invokes registered functions from the newest slot backward.

## Dependencies
Includes `config.h`, `ansidecl.h`, `libiberty.h`, `stdio.h`, and `stddef.h`, then uses `malloc` for additional chunks.

## Integration Points
This file only makes sense together with `xexit.c`, which calls the installed `_xexit_cleanup` hook before process termination. It is also part of the failure path used by `xmalloc`.

## Risks
Registrations are process-global and unsynchronized, so the facility is not thread-safe. Cleanup chunks beyond the static first chunk are never freed, which is fine at process end but means long-lived programs pay monotonic memory growth for registrations. Callers must remember to use `xexit`, not plain `exit`, or handlers will be skipped.

## Test/Build Signals
No direct test file is listed. The source comments and the explicit `extern void (*_xexit_cleanup)` linkage to `xexit.c` are the main behavioral signals.
