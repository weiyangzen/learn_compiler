# Research: sources/linux/drivers/char/tpm/tpm-dev.h
## Purpose
This header defines the shared per-file state and common character-device helpers used by TPM device nodes. It is the local interface between thin frontend files and `tpm-dev-common.c`.

## Important APIs/Data Structures
- `struct file_priv` stores the target chip, optional `tpm_space`, mutex, timeout timer, async and timeout work items, wait queue, response bookkeeping, and a `TPM_BUFSIZE` command/response buffer.
- Declares `tpm_common_open()`, `tpm_common_read()`, `tpm_common_write()`, `tpm_common_poll()`, and `tpm_common_release()`.

## Control Flow
The header has no runtime logic, but the fields in `struct file_priv` define the state machine for userspace TPM I/O: one buffered command, one buffered response, optional asynchronous execution, and optional TPM2 virtualized resource space.

## Dependencies
- Includes `<linux/poll.h>` and `tpm.h`.
- Assumes the broader TPM core provides `struct tpm_chip`, `struct tpm_space`, and `TPM_BUFSIZE`.

## Integration Points
- Included by `tpm-dev.c` and `tpm-dev-common.c`.
- Also relevant to the TPM2 resource-manager device implementation because that path shares the same common helpers and `file_priv` layout.

## Risks
- The fixed embedded `data_buffer[TPM_BUFSIZE]` makes buffer sizing part of the ABI between frontend and common code.
- Any future change to the common state machine must update this struct carefully because timer/workqueue lifetime and mutex protection are encoded here.

## Test/Build Signals
- Compile integrity depends on this header matching `tpm-dev-common.c` field usage exactly.
- `TPM_BUFSIZE` binding here is a build-time signal that userspace command size limits come from the TPM core header, not per-device policy.
