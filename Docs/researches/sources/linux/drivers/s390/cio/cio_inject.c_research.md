# Research: sources/linux/drivers/s390/cio/cio_inject.c

## Purpose
Implements a debugfs interface for injecting artificial Channel Report Words into the CIO machine-check handling path. It is intended for testing CRW processing without requiring hardware events.

## Important APIs/Data Structures
Defines static key `cio_inject_enabled`, `crw_inject_lock`, and a single pending `crw_inject_data` pointer. `stcrw_get_injected()` is the retrieval hook that mimics `stcrw()` return behavior. Debugfs write handlers are `enable_inject_write()` and `crw_inject_write()`.

## Control Flow
Writing `1` to `enable_inject` enables the static branch. Writing seven hex fields to `crw_inject` parses a `struct crw`, stores one pending copy under the spinlock, and calls `crw_handle_channel_report()`. The CRW collection path later calls `stcrw_get_injected()`, copies the pending CRW, frees it, and returns success.

## Dependencies
Depends on debugfs, CIO debugfs directory creation, CRW structures, static keys, spinlocks, user-copy helpers, and the CRW machine-check collector.

## Integration Points
Exposes `/sys/kernel/debug/s390/cio/enable_inject` and `crw_inject`. Integrates with the lower-level STCRW abstraction through `stcrw_get_injected()` declared in `cio_inject.h`.

## Risks
Only one injected CRW can be pending; additional writes return `-EBUSY`. Input parsing accepts raw field values and relies on CRW handlers to cope with invalid combinations. Injection is gated by a debugfs control but should remain test-only.

## Test/Build Signals
Build when `CONFIG_CIO_INJECT` is enabled. Runtime signals include debugfs file creation, successful enable/disable static key writes, expected `-EINVAL` for bad input or disabled injection, and CRW handler activation after a valid injection.
