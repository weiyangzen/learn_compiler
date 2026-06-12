# Research: sources/linux/drivers/iio/adc/mcp320x.c

## Purpose
This file implements a shared IIO SPI driver for Microchip MCP3001/2/4/8, MCP3201/2/4/8, MCP3301, and MCP3550/3551/3553 ADC families. It handles single-channel receive-only converters, multi-channel command/addressed converters, differential channels, and long-conversion delta-sigma parts.

## Important APIs/data structures
- `struct mcp320x_chip_info` stores channel table, channel count, resolution, and optional conversion time.
- `struct mcp320x` stores prebuilt SPI messages/transfers, VREF regulator, mutex, chip metadata, and DMA-safe TX/RX buffers.
- `mcp320x_channel_to_tx_data()` encodes start, single-ended/differential, and channel bits for multi-channel devices.
- `mcp320x_adc_conversion()` runs optional start-conversion timing, executes the SPI message, and decodes raw results per device family.
- Channel macros generate single-ended and differential IIO voltage channels with shared scale.

## Control flow
Probe chooses chip metadata from the SPI ID, configures the IIO channel table, builds either a receive-only SPI message for one-channel devices or a TX+RX message for multi-channel devices, adds special conversion-start handling for MCP355x parts, performs a two-conversion wake/reset sequence for those parts, enables the `vref` regulator, initializes the mutex, and registers the direct-mode IIO device.

Raw reads lock the driver, determine the device index from the SPI ID, perform a conversion for the channel, and return the decoded integer. Scale reads query the VREF regulator voltage and return millivolts divided by `2^resolution`.

## Dependencies
The driver depends on SPI messages/transfers, regulator consumers, IIO direct mode, mutexes, big-endian helpers, sign extension, and OF/SPI ID tables for all supported Microchip variants.

## Integration points
Board descriptions must provide a `vref` regulator. SPI mode is particularly relevant for MCP355x parts: mode 0 adds a data-ready bit that changes receive length and decode shifting. Userspace sees voltage channels with single-ended and differential entries according to chip family.

## Risks
The decode logic is highly device-index-specific; wrong ID data yields wrong bit alignment and sign handling. MCP355x wake/reset sequencing intentionally ignores return values from two early conversions. Scale is shared by voltage type and assumes a stable VREF. In the local snapshot, `mcp3202_channels` has a duplicated `static const` declaration line that would block compilation.

## Test/build signals
Build signals include all SPI ID and OF compatible entries compiling and channel tables matching chip metadata. Runtime tests should cover representative 10-bit, 12-bit, signed MCP3301, and MCP355x devices; verify VREF scale, differential channel command encoding, MCP355x mode-dependent receive length, and mutex-protected concurrent raw reads.
