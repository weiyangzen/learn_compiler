# Research: sources/linux/drivers/char/tpm/tpmrm-dev.c

## Purpose
- Implements the file operations for TPM resource-manager character devices.
- Associates each open file with its own TPM 2.0 resource-management space object.

## Important APIs and Data Structures
- `struct tpmrm_priv` pairs the generic `file_priv` with a `tpm_space`.
- `tpmrm_open()` allocates the private object, initializes the TPM 2.0 space buffer, and calls `tpm_common_open()`.
- `tpmrm_release()` tears down the common file state, deletes the TPM 2.0 space, and frees the private object.
- `tpmrm_fops` publishes the open/read/write/poll/release methods.

## Control Flow
- On open, the code derives the owning `tpm_chip` from the inode's cdev, allocates per-file state, initializes a TPM 2.0 handle space, and hands control to the common TPM file-open helper.
- Normal I/O flows through `tpm_common_read`, `tpm_common_write`, and `tpm_common_poll`.
- On release, the per-file TPM 2.0 resource space is explicitly deleted after the common TPM file release path.

## Dependencies
- Depends on `tpm-dev.h` and the common TPM character-device helpers.
- Requires TPM 2.0 space management helpers such as `tpm2_init_space()` and `tpm2_del_space()`.

## Integration Points
- Used by the TPM device layer to back `/dev/tpmrm*` style resource-manager nodes.
- Sits above transport drivers; it is independent of I2C/SPI/MMIO and only depends on an already registered `tpm_chip`.

## Risks
- The file assumes TPM 2.0 space allocation is mandatory for each open; failures collapse to open failure.
- Resource cleanup order matters because `tpm_common_release()` and `tpm2_del_space()` touch overlapping chip state.

## Test/Build Signals
- Build signal: no standalone module registration; this file contributes file operations to the TPM device layer.
- Runtime signal: successful open should allocate isolated TPM 2.0 spaces for separate file descriptors.
- Fault signal: open returning `-ENOMEM` or resource-manager behavior failing across concurrent users would point back to this layer.
