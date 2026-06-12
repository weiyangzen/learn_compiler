# Research: sources/linux/drivers/char/tpm/tpm_tis_spi_main.c

## Purpose
- Implements the generic TIS-over-SPI transport and the SPI bus glue that binds TPM SPI devices to the common TIS core.
- Supports both full-duplex and half-duplex SPI controllers, including TCG wait-state handling.

## Important APIs and Data Structures
- `tpm_tis_spi_flow_control()` polls the SPI bus until the TPM signals the end of wait states.
- `tpm_tis_spi_transfer_full()` and `tpm_tis_spi_transfer_half()` implement the two controller-mode variants.
- `tpm_tis_spi_transfer()` selects the right transfer path based on controller flags.
- `tpm_tis_spi_init()` allocates the shared I/O buffer, records the SPI device, and enters `tpm_tis_core_init()`.
- `tpm_tis_spi_driver_probe()` selects either the generic SPI probe or `cr50_spi_probe()` based on firmware or SPI IDs.

## Control Flow
- Probe allocates `struct tpm_tis_spi_phy`, chooses the generic flow-control callback, enables hardware flow-control mode on half-duplex controllers when needed, derives an IRQ if present, and initializes the TIS core.
- Each SPI register access sends a four-byte SPI TPM header, waits through TPM flow control, then transfers up to `MAX_SPI_FRAMESIZE` bytes of data.
- The full-duplex path bus-locks the controller and manages chip-select framing explicitly; the half-duplex path emits phased transfers that let controllers with TPM-specific hardware flow control do the waiting.
- Remove unregisters the chip and calls `tpm_tis_remove()`.

## Dependencies
- Depends on SPI core APIs, the TPM core, the TIS core/header, and the optional Cr50 SPI helper header.
- Reuses generic TPM suspend handling and optional Cr50-specific resume logic through `tpm_tis_spi_resume`.

## Integration Points
- Registers as `tpm_tis_spi` with SPI IDs, OF compatibles, and an ACPI match.
- Serves as the bus glue for both standard SPI TPMs and Cr50 devices by dispatching probe through match data or `spi_device_id`.

## Risks
- Correct chip-select and wait-state handling depend on controller capabilities; the full-duplex and half-duplex paths have materially different behavior.
- Flow-control timeout policy is generic and may not fit unusual devices unless a specialized probe path like Cr50 overrides it.
- Frame size is capped at 64 bytes, so larger transfers are fragmented; regressions here would affect nearly every command.

## Test/Build Signals
- Build signal: module SPI driver registration and a clear split between generic and Cr50 probe handlers.
- Runtime signal: IRQ presence, half-duplex controller flags, and TPM registration success determine which transport path is active.
- Fault signal: `-ETIMEDOUT` from flow control or SPI sync failures are the main transport-level diagnostics.
