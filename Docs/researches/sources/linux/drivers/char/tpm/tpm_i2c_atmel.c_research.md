# Research: sources/linux/drivers/char/tpm/tpm_i2c_atmel.c

## Purpose
- Implements a simple I2C TPM transport for Atmel AT97SC3204T devices.
- Adapts a device that does not expose the usual TIS locality/status model and instead moves raw TPM frames over I2C.

## Important APIs and Data Structures
- `struct priv_data` caches a partially read response in a small local buffer and tracks the buffered length.
- `i2c_atmel_send()` writes the full TPM frame via `i2c_master_send()`.
- `i2c_atmel_read_status()` performs the actual read attempt and returns a synthetic `ATMEL_STS_OK` completion bit.
- `i2c_atmel_recv()` either serves the buffered response or re-reads the entire frame once the length is known.

## Control Flow
- Probe checks plain I2C capability, allocates a TPM chip plus private state, applies fixed timeout defaults, and registers the chip.
- The TPM core polls `status()`, which for this driver means "try reading the response now".
- Once a read succeeds, `recv()` parses the TPM header length and either copies the buffered bytes or fetches the full response from the device.
- Remove only unregisters the chip; state is devm-managed.

## Dependencies
- Depends on the generic TPM core and raw I2C transfer helpers.
- Uses no interrupt support and no locality management.

## Integration Points
- Registers as an `i2c_driver` with DT match `"atmel,at97sc3204t"`.
- Exposes a standard `tpm_class_ops` implementation with synthetic completion semantics so the common TPM core can treat the device like a normal TPM.

## Risks
- Transport completion is inferred from a successful read, so timeout behavior depends heavily on device-specific I2C semantics.
- The driver does not support cancellation and logs an error if cancellation is requested.
- There is no explicit device identity probe; registration relies on TPM startup behavior to confirm the device is real.

## Test/Build Signals
- Build signal: standard `module_i2c_driver()` registration plus simple PM hooks using `tpm_pm_suspend` and `tpm_pm_resume`.
- Runtime signal: debug logging around send, status-read, and reread paths helps confirm transport behavior.
- Validation signal: successful startup requires the upper TPM core to talk to the device without a separate vendor-ID probe.
