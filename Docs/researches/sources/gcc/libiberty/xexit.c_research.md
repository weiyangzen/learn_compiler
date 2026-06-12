# Research: sources/gcc/libiberty/xexit.c

## Purpose
Centralizes libiberty's custom process termination path so registered `xatexit` handlers run before the final libc `exit`.

## Important APIs/Data Structures
Public API: `void xexit (int code)`. The key exported data item is `_xexit_cleanup`, a function pointer that `xatexit.c` installs lazily.

## Control Flow
`xexit` checks whether `_xexit_cleanup` is non-null, calls it if present, and then delegates to the system `exit(code)`.

## Dependencies
Includes `config.h`, `stdio.h`, optional `stdlib.h`, and `libiberty.h`.

## Integration Points
This file is the termination half of the `xatexit` pair and is also used by `xmalloc_failed` to abort on allocation failure after printing diagnostics.

## Risks
Any caller that bypasses `xexit` and calls libc `exit` directly will skip `xatexit` registrations. Cleanup ordering is whatever `xatexit_cleanup` implements; `xexit` itself does not defend against recursive or failing handlers.

## Test/Build Signals
There is no direct test in the provided list. The file is small and its key build signal is the shared `_xexit_cleanup` variable consumed by `xatexit.c` and `xmalloc.c`.
