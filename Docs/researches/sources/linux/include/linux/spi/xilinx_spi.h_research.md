# Research: sources/linux/include/linux/spi/xilinx_spi.h

## Purpose
This header defines platform data for the Xilinx SPI controller driver.

## Important APIs/data structures
`struct xspi_platform_data` contains an optional `spi_board_info` array, number of devices, chip-select count, bits per word, and `force_irq` flag for QSPI transaction requirements.

## Control flow
Platform code passes this structure to the controller driver. During probe, the driver can register described devices, configure chip-select and word-size limits, and choose IRQ-forced behavior if requested.

## Dependencies
It includes kernel types and forward-declares `struct spi_board_info`.

## Integration points
The platform data links Xilinx controller hardware description, static SPI device creation, and SPI core registration.

## Risks
Incorrect device count or chip-select count can create invalid child devices. `force_irq` changes transfer handling assumptions and must match hardware needs.

## Test/build signals
Build signals include Xilinx SPI platform code compiling. Runtime signals include child device creation, supported word-size handling, and IRQ-driven transfer behavior when forced.
