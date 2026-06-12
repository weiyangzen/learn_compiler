# Research: sources/linux/drivers/char/tpm/st33zp24/i2c.c
## Purpose
This file implements the I2C transport shim for the ST33ZP24 TPM. It translates generic register send/receive requests from the shared core into the ST33ZP24-specific I2C framing protocol and registers the device as an `i2c_driver`.

## Important APIs/Data Structures
- `struct st33zp24_i2c_phy` stores the `i2c_client` and a temporary transfer buffer.
- `write8_reg()` and `read8_reg()` implement the low-level ST33ZP24 I2C register protocol.
- `st33zp24_i2c_send()` and `st33zp24_i2c_recv()` populate the exported `st33zp24_phy_ops`.
- `st33zp24_i2c_probe()` allocates transport state and delegates real TPM setup to `st33zp24_probe()`.
- `st33zp24_i2c_driver` binds OF, ACPI, and I2C IDs to the probe/remove callbacks.

## Control Flow
On probe, the driver validates that the adapter supports plain I2C transactions, allocates a `st33zp24_i2c_phy`, stores the client pointer, and calls `st33zp24_probe()` with the transport ops and IRQ number. The shared core later invokes `.send` and `.recv`, which add the ST-specific register framing and use `i2c_master_send()` / `i2c_master_recv()`. On remove, the file recovers the `tpm_chip` from client data and hands teardown to `st33zp24_remove()`.

## Dependencies
- I2C core, OF matching, ACPI matching, and Linux TPM headers.
- Shared TPM core interfaces from `../tpm.h` and ST33ZP24 declarations from `st33zp24.h`.
- PM callbacks `st33zp24_pm_suspend()` and `st33zp24_pm_resume()` defined in `st33zp24.c`.

## Integration Points
- Supplies the physical `send`/`recv` callbacks consumed by the shared ST33ZP24 core in `st33zp24.c`.
- Registers compatible strings `st,st33zp24-i2c` and ACPI ID `SMO3324`.
- Uses the common probe/remove and PM flows rather than reimplementing TPM lifetime handling locally.

## Risks
- `read8_reg()` relies on a dummy-byte write followed by a read; transport quirks or adapter limitations can break communication even if generic I2C support exists.
- Return-value handling is transport-specific: some paths expect exact byte counts rather than generic zero/nonzero success semantics.
- The local buffer is fixed at `ST33ZP24_BUFSIZE + 1`, so the shared core must never exceed that transport framing budget.

## Test/Build Signals
- Built only when `CONFIG_TCG_TIS_ST33ZP24_I2C` is enabled.
- Probe succeeds only if `i2c_check_functionality(..., I2C_FUNC_I2C)` passes and the shared core can initialize the chip.
- OF, ACPI, and I2C modalias tables are the key device-discovery signals.
