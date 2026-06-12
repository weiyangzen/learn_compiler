# Research: sources/linux/drivers/char/tpm/st33zp24/spi.c
## Purpose
This file implements the SPI transport shim for the ST33ZP24 TPM. It packages TIS-style register accesses into the ST33ZP24 SPI framing format, performs latency probing, and registers the chip as a `spi_driver`.

## Important APIs/Data Structures
- `struct st33zp24_spi_phy` holds the `spi_device`, tx/rx scratch buffers, and the discovered SPI latency.
- `st33zp24_status_to_errno()` maps device-specific SPI status codes to Linux errno values.
- `st33zp24_spi_send()`, `st33zp24_spi_read8_reg()`, and `st33zp24_spi_recv()` implement transport operations.
- `st33zp24_spi_evaluate_latency()` probes the device to find a working dummy-byte latency setting.
- `st33zp24_spi_probe()` allocates transport state, probes latency, and delegates setup to `st33zp24_probe()`.

## Control Flow
Probe allocates the physical transport object, stores the SPI device pointer, discovers an acceptable latency by repeatedly reading `TPM_INTF_CAPABILITY`, and then calls the shared core probe. Send/receive paths build an ST33ZP24 SPI header, append FIFO lengths when needed, include the configured number of dummy bytes, and execute a single `spi_sync_transfer()`. The result byte is then translated into Linux error semantics before the shared core sees it.

## Dependencies
- SPI core, OF/ACPI match tables, Linux TPM headers, and the shared ST33ZP24 declarations.
- Runtime PM uses `st33zp24_pm_suspend()` and `st33zp24_pm_resume()` from the shared core.

## Integration Points
- Provides the `st33zp24_phy_ops` used by `st33zp24.c`.
- Registers compatible string `st,st33zp24-spi` and ACPI ID `SMO3324`.
- The latency probe is an SPI-only preprocessing step before the generic TPM core logic starts.

## Risks
- The driver depends on discovering a valid latency below `MAX_SPI_LATENCY`; failure leads to `-ENODEV`, which can look like missing hardware.
- Buffer sizing assumes worst-case command plus response plus latency budget in one static array; any future protocol expansion must preserve this invariant.
- Status-code interpretation is ST-specific and lossy, collapsing several firmware errors into `-EPROTO` or `-EMSGSIZE`.

## Test/Build Signals
- Built only when `CONFIG_TCG_TIS_ST33ZP24_SPI` is enabled.
- Successful probe requires both SPI communication and a valid latency result from `st33zp24_spi_evaluate_latency()`.
- The SPI/OF/ACPI ID tables provide the expected module-autoload signals.
