# Research: sources/linux/drivers/char/tpm/tpm_ftpm_tee.c

## Purpose
- Implements a TPM frontend that routes TPM commands into a firmware TPM trusted application running in a TEE, specifically OP-TEE.
- Registers either as a TEE client driver or as a platform driver for systems that describe the device differently.

## Important APIs and Data Structures
- `ftpm_tee_tpm_op_send()` is the only TPM transport callback; it marshals the command into shared memory, invokes the TA, and copies the response back.
- `struct ftpm_tee_private` from the companion header stores the TPM chip, TEE context, session, and shared memory handle.
- `ftpm_tee_probe_generic()` performs context creation, session open, shared memory allocation, chip allocation, and chip registration.
- `ftpm_tee_remove_generic()` tears down registration, shared memory, session, and context.

## Control Flow
- Module init registers both the platform driver and the TEE client driver.
- Probe opens a TEE context filtered by `ftpm_tee_match()`, opens a TA session using the fixed fTPM UUID, allocates one shared memory buffer, allocates a TPM chip, marks it TPM 2.0 and synchronous, then registers it.
- Each TPM command uses `FTPM_OPTEE_TA_SUBMIT_COMMAND` with one input and one in/out memref in the shared buffer.
- Remove and shutdown paths unwind the TEE resources and unregister the chip.

## Dependencies
- Depends on the generic TEE client API, OP-TEE capability matching, UUID helpers, and the TPM core.
- Uses the TA contract defined by the Microsoft fTPM sample UUID and function IDs.

## Integration Points
- Integrates with both `tee_client_driver` and `platform_driver` registration models.
- Uses `tpm_chip_alloc()` and `tpm_chip_register()` so the rest of the TPM stack sees a standard synchronous TPM 2.0 device.
- Matches DT via `"microsoft,ftpm"` and TEE devices via the TA UUID.

## Risks
- Shared memory size is hard-limited to `MAX_COMMAND_SIZE + MAX_RESPONSE_SIZE`; larger TA contracts would fail.
- Probe treats TEE session failures mostly as hard errors except for `-ENOENT`, which is translated to `-EPROBE_DEFER`.
- Shutdown frees TEE resources directly without unregistering the chip, which is fine for shutdown semantics but is different from the remove path.
- The driver trusts the TA response header length after sanity checks; malformed TA output still results in TPM I/O failure.

## Test/Build Signals
- Build signal: the file is tied to TEE/OP-TEE and TPM support and exposes standard `module_init` and `module_exit` hooks.
- Runtime signal: errors are logged for context, session, shared memory, invoke, and registration failures.
- Integration signal: a successful probe produces a standard `/dev/tpm*` device backed by a TEE TA rather than by a bus transport.
