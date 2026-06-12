# Research: sources/linux/drivers/net/wireless/marvell/libertas/if_sdio.h

## Purpose
`if_sdio.h` defines the SDIO register map, interrupt bits, status bits, firmware-status registers, block size, and host power-up constants used by the Libertas SDIO transport.

## Important APIs/data structures
The header contains only macros. Key register offsets include `IF_SDIO_IOPORT`, `IF_SDIO_H_INT_MASK`, `IF_SDIO_H_INT_STATUS`, `IF_SDIO_STATUS`, `IF_SDIO_SCRATCH`, `IF_SDIO_FW_STATUS`, `IF_SDIO_RX_LEN`, `IF_SDIO_RX_UNIT`, and `IF_SDIO_EVENT`. Important bit definitions are `IF_SDIO_H_INT_DNLD`, `IF_SDIO_H_INT_UPLD`, `IF_SDIO_IO_RDY`, `IF_SDIO_UL_RDY`, `IF_SDIO_DL_RDY`, and `IF_SDIO_FIRMWARE_OK`.

## Control flow
No executable flow is present. `if_sdio.c` uses these constants to poll readiness, acknowledge interrupt causes, derive RX lengths, test firmware load status, and wake SD8688-style devices from deep sleep by writing `HOST_POWER_UP` to `CONFIGURATION_REG`.

## Dependencies
The macros are hardware-facing and implicitly depend on the Marvell SDIO function register layout. They are consumed with Linux SDIO byte and block accessors.

## Integration points
This header is coupled tightly to `if_sdio.c`. The interrupt mask/status constants select which branches run in `if_sdio_interrupt`, and the firmware status constants drive `if_sdio_prog_firmware` and `if_sdio_finish_power_on`.

## Risks
Incorrect offsets or bit masks can make probe, interrupt delivery, firmware detection, or deep sleep wake fail silently. `IF_SDIO_BLOCK_SIZE` affects transfer alignment and therefore firmware stability. The scratch register distinction between old and newer models must remain consistent with model selection in the C file.

## Test/build signals
Compile coverage comes from the SDIO transport. Runtime validation is visible through successful I/O port discovery, firmware-ready detection, interrupt-driven packet upload/download, and deep sleep entry/exit on supported cards.
