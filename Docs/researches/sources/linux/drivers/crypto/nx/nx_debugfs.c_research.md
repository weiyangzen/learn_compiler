# Research: sources/linux/drivers/crypto/nx/nx_debugfs.c

## Purpose
Adds optional debugfs instrumentation for the NX encryption driver’s runtime counters.

## Important APIs/Data Structures
- `nx_debugfs_init(struct nx_crypto_driver *drv)`: creates the `nx-crypto` debugfs directory and counter files.
- `nx_debugfs_fini(struct nx_crypto_driver *drv)`: recursively removes that subtree.
- Exposes fields from `drv->stats`: AES/SHA operation counters, byte counters, error count, last error, and last error PID.

## Control Flow
- `nx_register_algs()` in `nx.c` calls `NX_DEBUGFS_INIT(&nx_driver)` once OF properties are ready and before algorithms are registered.
- `nx_remove()` calls `NX_DEBUGFS_FINI(&nx_driver)` during teardown if the driver reached `NX_OKAY`.
- When `CONFIG_DEBUG_FS` is disabled, the wrappers in `nx.h` compile these calls out completely.

## Dependencies
- Linux `debugfs`.
- Shared driver/stat structures from `nx.h`.

## Integration Points
- Purely observational; it does not alter crypto behavior.
- Complements the stats updates spread across `nx.c`, AES files, and SHA files.

## Risks
- Counters are exported by referencing the embedded atomic counter fields directly; any future stats layout changes must preserve compatibility with the debugfs access pattern.
- No error handling around `debugfs_create_*()` means missing entries degrade observability silently.

## Test/Build Signals
- Only built into `nx-crypto.o` when `CONFIG_DEBUG_FS=y`.
- Runtime signal is presence of `debugfs` entries under the `nx-crypto` root plus live counter increments during crypto traffic.
