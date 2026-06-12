# Research: sources/linux/include/linux/spi/spi_oc_tiny.h

## Purpose
This header defines platform data for the OpenCores tiny SPI controller.

## Important APIs/data structures
`struct tiny_spi_platform_data` contains the input clock frequency and programmable baud-divider width.

## Control flow
Platform code supplies clock and divider information. The driver uses it when calculating transfer speeds, especially when the divider is programmable.

## Dependencies
It uses basic unsigned integer types and has no direct includes.

## Integration points
The platform data connects OpenCores tiny SPI hardware description to SPI controller speed setup.

## Risks
Incorrect input frequency or divider width yields wrong SCK rates. The fields matter only when the divider is programmable, so driver behavior may vary by hardware configuration.

## Test/build signals
Build signals include driver/platform compilation. Runtime signals include measured SPI clock rates matching requested speeds within hardware limits.
