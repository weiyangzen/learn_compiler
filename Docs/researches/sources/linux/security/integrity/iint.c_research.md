# Research: sources/linux/security/integrity/iint.c

## Purpose
This file provides shared integrity subsystem helpers: a securityfs root directory, a kernel file-read wrapper, and late key loading for IMA/EVM.

## Important APIs/data structures
- Global `integrity_dir` is the `/sys/kernel/security/integrity` dentry.
- `integrity_kernel_read()` wraps `__kernel_read()` for IMA hashing reads.
- `integrity_load_keys()` calls `ima_load_x509()` and conditionally `evm_load_x509()`.
- `integrity_fs_init()` and `integrity_fs_fini()` create and remove the shared securityfs directory.

## Control flow
`integrity_fs_init()` is idempotent if `integrity_dir` already exists. It creates the `integrity` directory under securityfs and handles `-ENODEV` specially. `integrity_fs_fini()` removes the directory only when it exists and is empty. Key loading runs after rootfs is ready so configured certificate paths can be read.

## Dependencies
The file depends on `securityfs_create_dir()`, `securityfs_remove()`, simple dentry emptiness checks, and IMA/EVM X.509 loader declarations from `integrity.h`.

## Integration points
IMA and EVM securityfs setup both call `integrity_fs_init()`, sharing the same parent directory. IMA crypto uses `integrity_kernel_read()` to read file contents without the checks done by `kernel_read()`.

## Risks
Directory teardown is conservative; leftover child entries intentionally prevent removal. Key loading order avoids duplicate EVM loading when `CONFIG_IMA_LOAD_X509` is active because IMA's loader also loads the EVM key to avoid appraisal issues.

## Test/build signals
Successful runtime setup produces `/sys/kernel/security/integrity`. Failures to create the directory log an error except when securityfs is disabled. Key loading depends on configured X.509 paths and logs through the loaders.
