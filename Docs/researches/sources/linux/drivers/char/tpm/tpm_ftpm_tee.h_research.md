# Research: sources/linux/drivers/char/tpm/tpm_ftpm_tee.h

## Purpose
- Defines the small shared contract between the fTPM TEE transport and its implementation file.
- Captures TA function IDs, buffer limits, and the per-device private state layout.

## Important APIs and Data Structures
- `FTPM_OPTEE_TA_SUBMIT_COMMAND` and `FTPM_OPTEE_TA_EMULATE_PPI` describe TA entry points.
- `MAX_COMMAND_SIZE` and `MAX_RESPONSE_SIZE` bound the shared memory layout.
- `struct ftpm_tee_private` stores the TPM chip pointer, TEE session ID, TEE context, and shared memory object.

## Control Flow
- The implementation allocates one `struct ftpm_tee_private` per device and stores it with `dev_set_drvdata()`.
- Shared memory is treated as a two-window buffer: command bytes at offset `0`, response bytes at offset `MAX_COMMAND_SIZE`.

## Dependencies
- Includes the TEE, TPM, and UUID kernel interfaces because the private state spans all three subsystems.

## Integration Points
- Used only by `tpm_ftpm_tee.c`, but it encodes the assumptions the driver makes about the TA ABI and memory layout.
- The constants directly shape the `tee_param` memrefs built during command submission.

## Risks
- Buffer sizes are compile-time fixed and can become a contract mismatch if the TA side evolves.
- The header exposes an emulate-PPI TA opcode that the current driver file does not use, which signals partial ABI coverage.

## Test/Build Signals
- Build signal: type and constant mismatches between this header and `tpm_ftpm_tee.c` would fail compilation quickly.
- Review signal: the presence of both command and response size caps is the main indicator for transport capacity.
