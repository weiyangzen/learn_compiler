# Research: sources/linux/drivers/char/tpm/tpm_tis_core.c

## Purpose
- Implements the shared TIS protocol engine used by MMIO, native I2C, SPI, and other TIS-like TPM transports.
- Owns locality management, command send/receive sequencing, timeout handling, interrupt setup, vendor quirks, and chip registration.

## Important APIs and Data Structures
- `tpm_tis_core_init()` is the central exported initializer that allocates/starts the TPM chip against transport-specific PHY ops.
- `tpm_tis_remove()` and `tpm_tis_resume()` are exported helpers for wrapper drivers.
- `wait_for_tpm_stat()`, `tpm_tis_request_locality()`, `tpm_tis_send_data()`, `tpm_tis_recv()`, and `tis_int_handler()` are the core protocol pieces.
- `struct tpm_tis_data` from the header is the long-lived per-chip state consumed throughout the file.
- Vendor override tables adjust timeouts and durations for known broken implementations.

## Control Flow
- `tpm_tis_core_init()` allocates the TPM chip, wires in the PHY ops and waitqueues, reads vendor identifiers, applies vendor or platform quirks, waits for startup, probes TPM 2.0 mode, bootstraps the chip, optionally probes and enables IRQs, then registers the chip.
- Transaction flow is locality request -> ensure `COMMAND_READY` -> burst-counted FIFO writes -> write `GO` -> wait for `DATA_AVAIL` or poll -> read header and body -> CRC validation if present -> return to ready state.
- Interrupt flow wakes either `read_queue` or `int_queue`, marks IRQs as tested, clears TPM interrupt status through locality 0, and falls back to polling if interrupt storms are detected.
- Suspend/resume re-enables interrupts and reruns TPM 1.2 self-test semantics where needed.

## Dependencies
- Depends on the generic TPM core, the transport-specific `tpm_tis_phy_ops`, ACPI, DMI, workqueues, waitqueues, and optional x86 CLKRUN control.
- Relies on helper functions from the TPM core such as `tpm2_probe()`, `tpm_chip_bootstrap()`, `tpm_get_timeouts()`, and `tpm_calc_ordinal_duration()`.

## Integration Points
- Shared by `tpm_tis.c`, `tpm_tis_i2c.c`, `tpm_tis_spi_main.c`, `tpm_tis_synquacer.c`, and any other wrapper that can expose TIS registers via `read_bytes`/`write_bytes`.
- Exports `tpm_tis_core_init()`, `tpm_tis_remove()`, and `tpm_tis_resume()` to the rest of the TPM subsystem.
- Supports optional transport-provided CRC validation via `phy_ops->verify_crc`.

## Risks
- The file carries many vendor and platform quirks, so changes in one path can easily regress obscure hardware.
- Locality reference counting and IRQ fallback logic are subtle; ordering bugs here can create silent invalid-status reads or interrupt storms.
- Error recovery uses retries for CRC mismatches, `STS_VALID` races, and response rereads, which can mask deeper transport issues unless logs are monitored.
- The core assumes the wrapper transport preserves the TIS register model closely enough; wrappers with partial semantics need extra care.

## Test/Build Signals
- Build signal: this file is the common dependency for multiple TPM transport drivers and exports symbols they link against.
- Runtime signal: successful init logs TPM version/device ID, while failures emit targeted messages for burstcount, status validity, timeout retrieval, IRQ probing, and interrupt storms.
- Integration signal: if wrapper drivers can register a chip and pass TPM self-tests/startup, `tpm_tis_core_init()` is the path that made that possible.
