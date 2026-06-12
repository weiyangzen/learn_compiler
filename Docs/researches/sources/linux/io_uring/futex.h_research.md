# Research: sources/linux/io_uring/futex.h

## Purpose
`futex.h` declares io_uring futex operation handlers and provides cancellation/cache stubs for non-futex builds.

## Important APIs/Data Structures
It declares prep and issue functions for futex wait, waitv, and wake. Under `CONFIG_FUTEX`, it declares cancel, remove-all, cache-init, and cache-free functions. Disabled builds return benign stub values.

## Control Flow
Disabled stubs return `0` for cancel, `false` for remove-all, `false` for cache init, and do nothing for cache free. Enabled builds call real implementations in `futex.c`.

## Dependencies
It includes `cancel.h` for `struct io_cancel_data` and cancellation helper types.

## Integration Points
Opcode definitions use futex prep/issue declarations. Ring setup/teardown and generic cancel code include this header regardless of `CONFIG_FUTEX`.

## Risks
The disabled `io_futex_cancel()` returning `0` differs from many "not found" conventions; callers must account for config-specific semantics. Enabled cancel paths require ring locking as implemented in `cancel.c`.

## Test/Build Signals
Builds with `CONFIG_FUTEX` enabled and disabled validate real/stub paths. Runtime futex operation tests require enabled futex support.
