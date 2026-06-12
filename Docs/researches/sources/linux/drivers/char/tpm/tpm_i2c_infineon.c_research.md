# Research: sources/linux/drivers/char/tpm/tpm_i2c_infineon.c

## Purpose
- Implements an older Infineon-specific I2C TPM 1.2 transport for SLB9635 and SLB9645 devices.
- Recreates TIS-style locality, burstcount, send, and receive logic directly on top of the vendor I2C framing rules.

## Important APIs and Data Structures
- `struct tpm_inf_dev` is a global singleton holding the current client, locality, shared transfer buffer, detected chip type, and adapter limits.
- `iic_tpm_read()` and `iic_tpm_write_generic()` implement the low-level I2C sequences, retries, guard-time sleeps, and SLB9635 versus SLB9645 handling.
- `request_locality()`, `release_locality()`, `get_burstcount()`, `tpm_tis_i2c_send()`, and `tpm_tis_i2c_recv()` mirror TIS concepts in driver-local code.
- `tpm_tis_i2c_init()` validates the vendor/device ID and registers the chip.

## Control Flow
- Probe enforces single-client operation, checks raw I2C support, stores the global client pointer, then calls the custom init path.
- Initialization allocates a TPM chip, seeds timeout defaults, requests locality 0, reads `TPM_DID_VID`, determines the chip variant, and registers the chip.
- Send acquires locality, drives `COMMAND_READY`, writes the frame in burst-sized chunks, checks `DATA_EXPECT`, then writes `GO`.
- Receive reads the TPM header first, then the remainder, checks for leftover data, sets `COMMAND_READY`, sleeps for reset cleanup, and releases locality.

## Dependencies
- Depends on the TPM core but does not reuse `tpm_tis_core.c`; this file contains its own TIS-like state machine.
- Depends on raw I2C locking and `__i2c_transfer()` because the device protocol needs precise control over combined operations and delays.

## Integration Points
- Registers as an `i2c_driver` with both legacy names and DT compatibles for Infineon devices.
- Presents `TPM_OPS_AUTO_STARTUP` class ops so the core will run normal TPM initialization on top of this vendor transport.

## Risks
- Global singleton state means the driver cannot safely support more than one chip at a time.
- The path is heavy on fixed sleeps and retry loops, so timing regressions on new adapters are plausible.
- Error handling sometimes collapses disparate failures into `-ENODEV`, which can hide transport-specific causes.
- Locality and cleanup are manual; missed release or reset paths would poison the next transaction.

## Test/Build Signals
- Build signal: standard I2C module registration and basic PM reuse from the generic TPM suspend/resume helpers.
- Runtime signal: vendor-ID validation and the "1.2 TPM" info log confirm successful identification.
- Diagnostic signal: the code logs failures for locality, header reads, burstcount, and leftover data checks, which are the main transport health indicators.
