# Research: sources/linux/fs/verity/init.c

## Purpose
`init.c` initializes the fs-verity subsystem and implements ratelimited fs-verity logging. It sets up hash-algorithm checks, cached-info infrastructure, verification workqueue, optional sysctls, optional signature support, and optional BPF kfunc registration.

## Important APIs/data structures
The file defines `fsverity_msg()`, plus the `fsverity_sysctl_table` when sysctl is enabled. The init entry point is `fsverity_init()` registered with `late_initcall`. With built-in signatures, `/proc/sys/fs/verity/require_signatures` is backed by `fsverity_require_signatures`.

## Control flow
At late init, `fsverity_init()` calls `fsverity_check_hash_algs()`, `fsverity_init_info_cache()`, `fsverity_init_workqueue()`, `fsverity_init_sysctl()`, `fsverity_init_signature()`, and `fsverity_init_bpf()`. `fsverity_msg()` rate-limits log output and includes superblock ID and inode number when an inode is available.

## Dependencies
The file depends on `fsverity_private.h`, tracepoint creation via `CREATE_TRACE_POINTS`, printk/rate-limit APIs, optional sysctl registration, and optional signature/BPF helper implementations.

## Integration points
All fs-verity files use `fsverity_warn()` and `fsverity_err()` macros that call `fsverity_msg()`. Initialization prepares global state used by `open.c` rhashtable/cache, `verify.c` workqueue, `signature.c` keyring, and `measure.c` BPF hooks.

## Risks
Initialization ordering matters: verification and open paths assume caches and workqueues exist before use. Logging is ratelimited, so repeated corruption or metadata errors may be suppressed. Sysctl availability depends on config, and signature policy only exists when built-in signatures are compiled.

## Test/build signals
Boot with fs-verity enabled and check that no init panic occurs. Signature builds should expose `/proc/sys/fs/verity/require_signatures`; non-signature builds should not. Tracepoint creation and workqueue allocation failures are build/boot-time signals.
