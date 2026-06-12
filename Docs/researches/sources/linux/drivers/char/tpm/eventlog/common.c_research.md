# Research: sources/linux/drivers/char/tpm/eventlog/common.c
## Purpose
This file is the common eventlog orchestration layer. It chooses a firmware log source, creates `securityfs` entries that expose the log to userspace, and provides shared `file_operations` for seqfile-based log readers.

## Important APIs/Data Structures
- `tpm_bios_measurements_ops` is the shared `file_operations` for binary and ASCII log exports.
- `tpm_read_log()` tries ACPI, EFI, then OF readers in order.
- `tpm_bios_log_setup()` initializes firmware log export for a chip.
- `tpm_bios_log_teardown()` removes the securityfs directory.
- Uses `struct tpm_chip_seqops`, `chip->bin_log_seqops`, and `chip->ascii_log_seqops` from the TPM core structures.

## Control Flow
When a TPM chip is registered, `tpm_bios_log_setup()` skips virtual TPMs, calls `tpm_read_log()`, and stops if no reader succeeds. On success it creates a `securityfs` directory named after the chip, selects TPM1 ASCII/binary or TPM2 binary `seq_operations`, and creates `binary_bios_measurements` plus `ascii_bios_measurements` for TPM1 devices. The open path grabs a device reference from the inode private data, opens a seqfile using the selected operations, and stores the chip pointer in `seq->private`; release drops the device reference.

## Dependencies
- `securityfs_create_dir()`, `securityfs_create_file()`, and `securityfs_remove()`.
- The reader entry points declared in `common.h`.
- TPM1/TPM2 seqfile implementations exported by `tpm1.c` and `tpm2.c`.

## Integration Points
- Called from `tpm_chip_register()` and `tpm_chip_unregister()` in `tpm-chip.c`.
- Bridges raw log population from ACPI/EFI/OF readers to userspace-visible `securityfs` files.
- Uses `TPM_CHIP_FLAG_VIRTUAL` and `TPM_CHIP_FLAG_TPM2` to decide whether eventlog export is applicable and which view to publish.

## Risks
- Failure after partial `securityfs` setup must unwind correctly; the file handles this by routing errors to `tpm_bios_log_teardown()`.
- It assumes the reader-specific `seq_operations` can safely parse whatever raw log source succeeded.
- If a reader returns a log version inconsistent with the actual bytes, userspace parsing will fail later rather than here.

## Test/Build Signals
- Securityfs presence is a runtime signal; the comments note `ENODEV` when securityfs is compiled out.
- Successful integration is visible through creation of `binary_bios_measurements` and, for TPM1, `ascii_bios_measurements`.
- Compiles whenever the core `tpm.o` is built because `eventlog/common.o` is unconditionally listed in the Makefile.
