# Research: sources/linux/sound/soc/codecs/rt5575-spi.c

## Purpose

`rt5575-spi.c` implements the SPI firmware transport used by the ALC5575/RT5575 codec driver when the device boots from SPI. It creates an SPI device from a phandle, writes firmware images to fixed DSP addresses using burst writes, and exposes helpers consumed by `rt5575.c`.

## Important APIs and Data Structures

`struct rt5575_spi_burst_write` is the packed wire buffer with command byte, little-endian address, 240-byte payload, and dummy byte. `rt5575_spi_get_device()` resolves a `spi-parent` phandle and optional chip-select index from the I2C device node, finds the SPI controller, checks chip-select range, and calls `spi_new_device()` with modalias `rt5575` and 10 MHz max speed.

`rt5575_spi_fw_load()` requests four firmware files and writes each to a fixed address. Firmware paths are `realtek/rt5575/rt5575_fw1.bin` through `rt5575_fw4.bin`; target addresses are `0x5f400000`, `0x5f600000`, `0x5f7fe000`, and `0x5f7ff000`.

## Control Flow

The I2C codec driver calls `rt5575_spi_get_device()` when the boot register indicates SPI boot mode. It then calls `rt5575_spi_fw_load()`, which loops over the firmware list, requests each blob, burst-writes the contents with `rt5575_spi_burst_write()`, and releases the firmware before moving to the next blob.

`rt5575_spi_burst_write()` chunks the payload into 240-byte segments, fills the packed command buffer, writes the current address in little-endian order, copies the current chunk into the data field, calls `spi_write()`, and advances the offset until the full firmware image is sent.

## Dependencies

The file depends on firmware loading, OF phandles, SPI controller lookup, dynamic SPI device creation, and `rt5575-spi.h` for exported declarations. It is only useful when `CONFIG_SND_SOC_RT5575_SPI` is enabled and the I2C device node provides the expected `spi-parent` property.

## Integration Points

`rt5575.c` uses this file to load firmware before registering the ASoC component on SPI-boot devices. Device-tree integration must connect the I2C codec node to an SPI controller and chip-select through `spi-parent`. Firmware packaging must provide all four `realtek/rt5575` binary blobs.

## Risks

`rt5575_spi_burst_write()` ignores `spi_write()` return values, so transfer failures are not propagated to firmware load. For the last partial chunk, the packed buffer is still written at full `sizeof(buf)`, and unused data bytes can contain previous chunk content. `rt5575_spi_get_device()` creates a new SPI device dynamically; lifecycle and duplicate creation need careful integration. Missing firmware aborts loading at the first failed request.

## Test and Build Signals

Build signals require SPI, OF, firmware loader, and exported helper declarations. Runtime signals include successful `spi-parent` resolution, valid chip-select check, SPI device creation, successful requests for all four firmware files, burst writes to all four target addresses, and subsequent firmware-start handshake success in `rt5575.c`.
