# Research: sources/linux/drivers/char/tpm/tpm_tis_i2c_cr50.c

## Purpose
- Implements the Google Cr50 and Ti50 TPM 2.0 I2C transport, which is TIS-like but has several behavior differences from generic I2C TPMs.
- Replaces fixed guard delays with an IRQ-or-timeout readiness model and handles Cr50-specific burst and status semantics.

## Important APIs and Data Structures
- `struct tpm_i2c_cr50_priv_data` stores the optional IRQ, completion object, and small write buffer.
- `tpm_cr50_i2c_read()` and `tpm_cr50_i2c_write()` perform the mandatory write-wait-read or write-wait sequences with retry handling.
- `tpm_cr50_request_locality()` and `tpm_cr50_release_locality()` own bus locking and locality transitions.
- `tpm_cr50_i2c_get_burst_and_status()` reads the full four-byte status register and extracts both status bits and burst count.
- `tpm_cr50_i2c_tis_send()` and `tpm_cr50_i2c_tis_recv()` implement the TPM transport callbacks.

## Control Flow
- Probe checks raw I2C support, allocates the chip and private state, forces TPM 2.0 and optionally firmware-power-managed flags, wires an IRQ if present, requests locality 0, validates the vendor ID, releases locality, and registers the chip.
- Each low-level read or write arms the completion, performs the transfer, then waits for either IRQ or a conservative timeout before continuing.
- Send waits for `COMMAND_READY`, writes chunks limited by `burstcnt - 1` because the address byte is part of the I2C write payload, verifies that `DATA_EXPECT` eventually clears, then writes `GO`.
- Receive reads an initial burst, infers the final expected size from the TPM header, reads the rest in burst-sized steps, then verifies `DATA_AVAIL` is clear.

## Dependencies
- Depends on the TPM TIS constants from `tpm_tis_core.h`, raw I2C transfers, completions, optional IRQ support, and device-property parsing.
- Does not use `tpm_tis_core.c`; the Cr50 protocol differences are large enough that the file carries its own send/recv/locality logic.

## Integration Points
- Registers as an `i2c_driver` for ACPI `GOOG0005` and DT `"google,cr50"`.
- Uses standard `tpm_class_ops` including locality callbacks, so the generic TPM core can still drive startup and commands normally.
- Recognizes Cr50 and both Ti50 vendor IDs and exposes firmware-power-management behavior through a device property.

## Risks
- Bus locking is managed inside locality helpers; incorrect call ordering would leave the I2C segment lock held or drop locality early.
- IRQ absence falls back to a fixed delay, which is safe but may penalize latency or mask readiness problems.
- Status handling assumes all four bytes of the register must be read or written together; generic I2C TPM assumptions would break this hardware.
- The file treats unexpected vendor IDs as fatal, so device tree or firmware mismatches are hard failures.

## Test/Build Signals
- Build signal: standalone I2C driver with PM support through generic TPM suspend/resume.
- Runtime signal: successful probe logs the Cr50/Ti50 variant, I2C address, IRQ, and vendor-derived ID.
- Fault signal: readiness timeouts, burst/status read failures, and "data still expected/available" errors identify the main protocol failure points.
