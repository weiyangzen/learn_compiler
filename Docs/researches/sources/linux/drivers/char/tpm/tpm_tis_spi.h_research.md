# Research: sources/linux/drivers/char/tpm/tpm_tis_spi.h

## Purpose
- Declares the shared SPI PHY state and helper entry points used by generic TIS-over-SPI and Cr50-over-SPI implementations.
- Provides Kconfig-conditioned stubs for optional Cr50 support and resume handling.

## Important APIs and Data Structures
- `struct tpm_tis_spi_phy` embeds `struct tpm_tis_data` and adds the `spi_device`, flow-control hook, ready completion, wake deadline, and shared I/O buffer.
- `tpm_tis_spi_init()` and `tpm_tis_spi_transfer()` are the transport helper functions implemented in `tpm_tis_spi_main.c`.
- `cr50_spi_probe()` and `tpm_tis_spi_resume()` are declared conditionally depending on Cr50 and PM support.

## Control Flow
- Wrapper probe functions allocate a transport object containing `struct tpm_tis_spi_phy`, set the appropriate `flow_control` callback, then call `tpm_tis_spi_init()`.
- When Cr50 support is not built, the inline `cr50_spi_probe()` stub fails with `-ENODEV`, letting generic probe paths compile cleanly.

## Dependencies
- Depends on the common TIS core header and SPI types supplied through implementation files.

## Integration Points
- Shared by `tpm_tis_spi_main.c` and `tpm_tis_spi_cr50.c`.
- Carries the buffer and completion fields that both generic and Cr50 SPI transports rely on for flow control and readiness tracking.

## Risks
- The header is a subsystem-internal ABI between two implementation files; field layout or stub behavior changes affect both.
- The generic and Cr50 paths share the same base structure, so accidental semantic overlap on fields like `wake_after` or `ready` could be subtle.

## Test/Build Signals
- Build signal: conditional extern-versus-inline behavior reflects whether Cr50 support is enabled.
- Review signal: the exported helper set is small and maps directly to the SPI transport lifecycle.
