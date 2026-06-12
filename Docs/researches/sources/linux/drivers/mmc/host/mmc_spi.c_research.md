# Research: sources/linux/drivers/mmc/host/mmc_spi.c

## Purpose
This file implements an SD/MMC-over-SPI host driver. It adapts MMC core requests to SPI command frames, SPI response formats, data tokens, CRC handling, busy polling, card-detect/power platform hooks, and SPI driver probe/remove registration for `mmc-spi-slot` devices.

## Important APIs/Data Structures
- `struct scratch` is the small command/status/token/CRC staging buffer used for command responses and data-transfer overhead.
- `struct mmc_spi_host` stores the MMC host, SPI device, power state, platform data, reusable SPI transfers/messages, scratch buffer, and an all-ones transmit buffer.
- Command helpers include `mmc_spi_command_send()`, `mmc_spi_response_get()`, `mmc_spi_wait_unbusy()`, and `mmc_spi_readtoken()`.
- Data helpers include `mmc_spi_setup_data_message()`, `mmc_spi_writeblock()`, `mmc_spi_readblock()`, and `mmc_spi_data_do()`.
- `mmc_spi_ops` exposes request, IOS, GPIO write-protect, and GPIO card-detect hooks; `mmc_spi_driver` registers the SPI driver.

## Control Flow
Probe rejects half-duplex SPI controllers, selects SPI mode 0 or 3, allocates the all-ones buffer, allocates an MMC host, sets SPI/MMC limits and capabilities, acquires platform data, allocates scratch space, sets up reusable readback messages, initializes optional platform card-detect/power glue, registers the host, requests optional CD/RO GPIOs, and triggers initial detection. A request locks the SPI bus, sends the command frame, performs data blocks if present, retries CRC data failures up to five times with an explicit stop command, sends the request stop command or deselects the card, unlocks the bus, and completes the MMC request. IOS changes optionally call platform power control, send the SPI-mode initialization clock sequence on power-on, grounds signals during power-off when possible, and updates SPI clock speed.

## Dependencies
- Linux MMC host/core/MMC SPI response helpers, SPI core, CRC7, CRC-ITU-T, scatterlist, bio/page mapping, unaligned access, GPIO slot helpers, platform data from `linux/spi/mmc_spi.h`, and scheduler/delay APIs.
- Requires a full-duplex SPI controller and 8-bit transfers.
- Optional platform data supplies OCR mask, card-detect/power callbacks, power-up delay, and extra MMC capabilities.

## Integration Points
- MMC core sees this as an `MMC_CAP_SPI` host with normal `request` and `set_ios` hooks but SPI-specific response encoding in `cmd->resp`.
- SPI core owns bus locking, chip-select behavior, transfer setup, device IDs, and OF matching.
- MMC GPIO helpers provide modern CD/RO handling, while legacy platform data can still provide init/exit and power switching.
- CRC and retry logic integrates protocol-level data token validation with MMC core retry/completion behavior.

## Risks
- SPI MMC protocol is timing-sensitive and unlike normal SPI devices; chip select, all-ones clocks, busy polling, and initialization polarity changes must be correct.
- Data paths map highmem pages with `kmap()` and process SG entries block-by-block, so large transfers are CPU-heavy and limited by `MMC_SPI_BLOCKSATONCE`.
- The driver contains workarounds for bit-shifted responses/tokens and late write responses, indicating real-card variability.
- CRC data errors trigger local retry by resending the last command up to five times, which can interact subtly with card state and stop handling.
- Power-off signal grounding is best-effort and has comments noting chip-select ambiguity.

## Test/Build Signals
- Build coverage requires SPI core, MMC core, CRC helpers, slot GPIO support, and optional platform data hooks.
- Probe logs report missing write-protect, missing poweroff, and card-detect polling state.
- Runtime signals include response timeout/error debug logs, read/write CRC errors, data-response errors, busy timeout, card-detect IRQs, and SPI setup failures during mode or clock changes.
