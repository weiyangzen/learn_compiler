# Research: sources/linux/drivers/block/drbd/drbd_debugfs.h

## Purpose
`drbd_debugfs.h` is the public internal interface for DRBD’s debugfs support. It declares lifecycle hooks for registering and removing debugfs entries, and it provides compiled-out no-op stubs when `CONFIG_DEBUG_FS` is disabled.

## Important APIs/data structures
- Initialization/teardown declarations: `drbd_debugfs_init()` and `drbd_debugfs_cleanup()`.
- Per-object hooks: `drbd_debugfs_resource_add()/cleanup()`, `drbd_debugfs_connection_add()/cleanup()`, `drbd_debugfs_device_add()/cleanup()`, and `drbd_debugfs_peer_device_add()/cleanup()`.
- There are no new data structures here; the header depends on DRBD core structs declared in `drbd_int.h`.

## Control flow
- When `CONFIG_DEBUG_FS` is enabled, the header exposes real function prototypes implemented in `drbd_debugfs.c`.
- When `CONFIG_DEBUG_FS` is disabled, the header replaces every hook with a `static inline` empty function. Callers can invoke the same API unconditionally, and the compiler erases the calls.
- This pattern keeps debugfs support orthogonal to the rest of DRBD object lifecycle code.

## Dependencies
- Includes kernel and module headers plus `drbd_int.h` for DRBD object type declarations.
- Controlled by the preprocessor symbol `CONFIG_DEBUG_FS`, which is also used in the DRBD Makefile to decide whether `drbd_debugfs.o` is linked.

## Integration points
- The header is the integration seam between core DRBD lifecycle code and optional debugfs instrumentation.
- It ensures that resource, connection, device, and peer-device creation/destruction code does not need `#ifdef CONFIG_DEBUG_FS` clutter around every hook site.
- Its stubs must stay aligned with the implementation signatures in `drbd_debugfs.c`.

## Risks
- Signature drift between this header and `drbd_debugfs.c` would break builds when debugfs is enabled.
- If the Makefile/header conditions fall out of sync, callers could either reference missing symbols or silently lose instrumentation unexpectedly.
- The no-op stubs are convenient, but they also make it easy to forget that observability code is absent in non-debugfs builds.

## Test/build signals
- The build-time signal is explicit: real declarations under `CONFIG_DEBUG_FS`, inline stubs otherwise.
- There is no runtime behavior in the disabled case, which is intentional and should be accounted for in observability tests.
