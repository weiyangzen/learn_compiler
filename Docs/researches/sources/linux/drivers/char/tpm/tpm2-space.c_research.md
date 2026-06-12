# Research: sources/linux/drivers/char/tpm/tpm2-space.c
## Purpose
This file implements TPM2 resource-manager spaces and virtual handle mapping. It allows a userspace-facing TPM file descriptor to hold transient objects and sessions across commands even though the kernel may save, flush, and reload those contexts around each transaction.

## Important APIs/Data Structures
- `tpm2_init_space()` and `tpm2_del_space()` allocate and destroy per-space backing buffers.
- `tpm2_prepare_space()` loads saved contexts into the TPM and remaps virtual handles in an outgoing command.
- `tpm2_commit_space()` remaps response handles back to virtual values and saves contexts out of the TPM again.
- `tpm2_load_context()`, `tpm2_save_context()`, and `tpm2_flush_space()` are the low-level context lifecycle helpers.
- `tpm_devs_add()` and `tpm_devs_remove()` create and remove the `/dev/tpmrmX` resource-managed device node.

## Control Flow
Before a TPM2 command is transmitted on a resource-managed file descriptor, `tpm2_prepare_space()` validates the command code, copies the caller's saved `tpm_space` into the chip work area, reloads contexts and sessions into the TPM, and rewrites any virtual transient handles in the command to physical handles. After command completion, `tpm2_commit_space()` remaps returned transient/session handles into stable virtual values, optionally filters `GET_CAPABILITY` handle listings, saves live contexts back into the space buffers, flushes what must leave the TPM, and copies the updated work space back to the file's private `tpm_space`.

## Dependencies
- TPM2 command metadata from `tpm2-cmd.c`, especially `tpm2_find_cc()` and `chip->cc_attrs_tbl`.
- Generic TPM transmission path via `tpm-dev-common.c`.
- TPM buffer helpers for parsing context load/save responses.

## Integration Points
- Used only when `tpm-dev-common.c` is given a non-NULL `struct tpm_space`, i.e. on resource-managed TPM2 devices.
- Creates the secondary `tpmrm` cdev registered from `tpm-chip.c`.
- Shares `chip->work_space` with the main TPM chip lifetime managed in `tpm-chip.c`.

## Risks
- Handle virtualization is correctness-critical: a mistake in command or response remapping can leak physical TPM handles to userspace or corrupt context ownership between file descriptors.
- The code assumes command-attribute metadata is complete and accurate for handle counting; unsupported or malformed commands are rejected early.
- Save/load failures can cause aggressive flushing, losing transient state for the affected space.

## Test/Build Signals
- TPM2 chips that are not in firmware-upgrade mode should expose `/dev/tpmrmX`; its presence is the main integration signal.
- Resource-manager correctness should be tested with commands that create transient objects, sessions, and `GET_CAPABILITY TPM2_CAP_HANDLES`.
- Logs like `session restored to wrong handle` or `out of slots` indicate serious space-virtualization issues.
