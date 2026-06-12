# Research: sources/linux/drivers/char/tpm/tpm-dev.c
## Purpose
This file provides the standard `/dev/tpmX` character-device frontend. It is thin by design and delegates almost all I/O behavior to the shared logic in `tpm-dev-common.c`.

## Important APIs/Data Structures
- `tpm_open()` maps an inode back to `struct tpm_chip`, enforces single-open semantics, allocates `struct file_priv`, and calls `tpm_common_open()`.
- `tpm_release()` invokes `tpm_common_release()`, clears the chip `is_open` bit, and frees `file_priv`.
- `tpm_fops` is the exported `file_operations` table attached to the TPM cdev in `tpm-chip.c`.

## Control Flow
Open resolves the chip from `inode->i_cdev`, atomically claims exclusive ownership with `test_and_set_bit()`, allocates per-file state, and delegates initialization. Release flushes and clears common buffered I/O state, releases the exclusive-open bit, and frees the private object. Read/write/poll are all forwarded directly through `tpm_fops` to the common implementation.

## Dependencies
- Depends on `tpm-dev.h` for the shared interfaces and `struct file_priv`.
- Bound to `struct tpm_chip.cdev` by `tpm_chip_alloc()` in `tpm-chip.c`.

## Integration Points
- The default TPM char device exposed by `tpm_chip_register()`.
- Shares the I/O core with TPM2 resource-managed devices, but unlike those, passes `NULL` for `struct tpm_space`.

## Risks
- Exclusive-open semantics mean only one process can use `/dev/tpmX` at a time; if a consumer leaks the fd, all later opens fail with `-EBUSY`.
- The correctness of open/close cleanup depends on always pairing `tpm_common_open()` and `tpm_common_release()` with bit manipulation on `chip->is_open`.

## Test/Build Signals
- Device usability is signaled by successful open without `-EBUSY`.
- Build/link correctness depends on `tpm_fops` matching the cdev initialization in `tpm-chip.c`.
