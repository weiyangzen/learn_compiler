# Research: sources/linux/drivers/char/tpm/tpm_i2c_nuvoton.c

## Purpose
- Implements the Nuvoton/Winbond TPM I2C transport used by WPCT301, NPCT501, and NPCT6xx families.
- Supports both polling and a limited interrupt mode where the IRQ only signals `DATA_AVAIL`.

## Important APIs and Data Structures
- `struct priv_data` stores the IRQ number, interrupt counter, and read waitqueue.
- `i2c_nuvoton_read_buf()` and `i2c_nuvoton_write_buf()` wrap SMBus block operations with debug traces.
- `i2c_nuvoton_wait_for_stat()` and `i2c_nuvoton_wait_for_data_avail()` centralize polling versus IRQ-backed waits.
- `i2c_nuvoton_send()` and `i2c_nuvoton_recv()` implement burst-based TPM frame transfer with response retry support.
- `get_vid()` probes the device identity, including a fallback read from the FIFO register for known broken firmware.

## Control Flow
- Probe validates the vendor/device ID, allocates the chip and private state, marks TPM 2.0 for matching IDs or DT data, seeds timeouts, and optionally wires an IRQ.
- If an IRQ exists, the driver performs a readiness/cleanup sequence so the one-shot interrupt path starts from a known state.
- Send repeatedly drives `COMMAND_READY`, writes chunks according to burstcount, checks `EXPECT`, writes `GO`, then waits for `DATA_AVAIL` using either IRQ or polling.
- Receive optionally uses `TPM_STS_RESPONSE_RETRY`, reads the available burst, parses the header length, drains the remainder, checks for leftover data, and returns the TPM to ready state.

## Dependencies
- Depends on SMBus block I/O, waitqueues, optional IRQ support, and the TPM core duration calculation helper.
- Does not use `tpm_tis_core.c`; it reimplements the required TIS state machine locally for this I2C framing.

## Integration Points
- Registers as an `i2c_driver` with both TPM 1.2 and TPM 2.0 IDs plus DT compatibles.
- Uses `tpm_calc_ordinal_duration()` so command execution wait time matches the TPM command ordinal.
- Reuses generic TPM suspend/resume PM hooks.

## Risks
- Interrupt support is narrow: the hardware only signals `DATA_AVAIL`, so every other state transition still depends on polling.
- The probe path has firmware-specific workarounds and can reject devices if VID/DID reporting is inconsistent beyond the known fallback.
- SMBus block size limits shape the entire transport, which makes adapter quirks relevant.
- Many transport failures are normalized to `-EIO`, so root cause separation depends on debug logs.

## Test/Build Signals
- Build signal: standard I2C module integration with optional DT-flagged TPM 2.0 support.
- Runtime signal: the VID/DID/RID info log and optional IRQ request success indicate a usable device.
- Behavioral signal: successful command processing should show IRQ wakeups or polling transitions without timeout logs from `i2c_nuvoton_wait_for_stat()`.
