# Research: sources/linux/include/linux/fsl_devices.h

## Purpose
`fsl_devices.h` defines shared platform data conventions and structures for older Freescale platform devices, especially USB2 and SPI controllers.

## Important APIs/Data Structures
USB enums describe controller version, operating mode, and PHY mode. `struct fsl_usb2_platform_data` carries controller/board configuration, port enables, workarounds, init/exit callbacks, MMIO/clock pointers, power budget, endian and erratum flags, suspend state, and register save fields. SPI support uses `struct fsl_spi_platform_data` with initial mode, bus number, CPU/DMA/QE/CPM flags, chipselect control callback, and sysclk. `struct mpc8xx_pcmcia_ops` supplies PCMCIA hardware and voltage callbacks. `fsl_deep_sleep()` is declared or stubbed.

## Control Flow
Platform code populates data, drivers consume it at probe, save/restore fields across suspend, and optional callbacks perform board-specific setup.

## Dependencies
It includes `linux/types.h` and forward-declares clock, platform, and SPI device types.

## Integration Points
Freescale USB host/device/OTG drivers, SPI drivers, PCMCIA code, and PPC suspend code integrate through these structures.

## Risks
Erratum and endian flags strongly affect hardware programming. Platform data must match board wiring, PHY type, and port enablement.

## Test/Build Signals
USB/SPI driver builds, probe with platform data, suspend/resume register restoration, PHY clock validation, chipselect callbacks, and deep-sleep configuration provide coverage.
