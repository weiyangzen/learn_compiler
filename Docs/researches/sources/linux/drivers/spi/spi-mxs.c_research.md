# Research: sources/linux/drivers/spi/spi-mxs.c

## Purpose

This file implements the Freescale/NXP MXS SSP-based SPI host driver for i.MX23 and i.MX28 style controllers. It exposes a half-duplex SPI controller using PIO for short transfers and DMA for larger transfers through the shared MXS SSP infrastructure.

## Important APIs/Data Structures

`struct mxs_spi` embeds `struct mxs_ssp`, a completion used for DMA transfer completion, and the last requested SCK rate. Main hooks are `mxs_spi_transfer_one()` as `transfer_one_message`, PM callbacks, and `mxs_spi_probe()`/`mxs_spi_remove()`. Transfer helpers include `mxs_spi_setup_transfer()`, `mxs_spi_cs_to_reg()`, `mxs_ssp_wait()`, `mxs_spi_txrx_pio()`, and `mxs_spi_txrx_dma()`.

DMA state is built per transfer with an array containing PIO register writes and one scatterlist per segment. Flags `TXRX_WRITE` and `TXRX_DEASSERT_CS` control direction and final CS deassertion.

## Control Flow

Probe gets IRQ, MMIO base, clock, compatible-specific SSP ID, optional `clock-frequency`, allocates a SPI host, configures half-duplex SPI capabilities, initializes the embedded SSP object, requests IRQ and DMA channel `rx-tx`, enables runtime PM, resumes hardware, sets the SSP clock, resets the hardware block, registers the controller, and drops the runtime PM reference.

For each SPI message, `mxs_spi_transfer_one()` programs chip-select bits into SSP `CTRL0`, iterates transfers, programs clock/mode/word length through `mxs_spi_setup_transfer()`, sets `effective_speed_hz`, computes whether to deassert CS after this transfer, then chooses PIO for transfers shorter than 32 bytes and DMA for larger transfers. TX and RX buffers are processed as separate half-duplex operations. On error it resets the SSP block and finalizes the message with status.

PIO transfers run byte-by-byte: set transfer count, set read/write direction, start the controller, optionally write or read the data register, wait for RUN transitions, and set `IGNORE_CRC` on the last byte when CS should deassert. DMA transfers split buffers into SG_MAXLEN or page-sized chunks for vmalloc buffers, construct PIO setup descriptors plus data descriptors, install a completion callback on the last descriptor, submit, wait for completion, and unmap all SG entries.

## Dependencies

The driver depends on the SPI core, MXS SSP register definitions/helper functions, DMAengine and MXS DMA control flags, platform OF probing, runtime/system PM, pinctrl PM states, clocks, IRQ handling, vmalloc page translation, scatterlist/DMA mapping, and STMP reset helpers.

## Integration Points

Device-tree compatibles are `fsl,imx23-spi` and `fsl,imx28-spi`. The controller exposes three chip selects, 8-bit words, CPOL/CPHA, half-duplex flag, and automatic runtime PM. It uses the shared SSP DMA channel named `rx-tx` and accepts `clock-frequency` as the default SSP core clock.

## Risks

The controller is half-duplex, so combined TX/RX semantics are not supported as full duplex. PIO and DMA paths manage CS deassertion through overloaded SSP bits, making transfer list position and `cs_change` handling important. DMA setup allocates one descriptor bundle per segment and has complex cleanup labels; mapping failures must correctly unmap already-mapped entries. vmalloc buffers are mapped one page at a time. IRQ handler only logs SSP status, while DMA completion is callback-driven, so data path errors primarily surface as timeouts. The error path resets the block, which may affect subsequent queued messages.

## Test/Build Signals

Build requires SPI, MXS SSP support, DMAengine, OF platform, PM, pinctrl, and STMP reset support. Runtime signals include successful DMA channel acquisition, `spi_register_controller()` success, no `DMA transfer timeout`, correct short-transfer PIO behavior, stable flash reads using larger DMA transfers, correct CS handling across multi-transfer messages, and suspend/resume/runtime PM restoring clock and pinctrl state.
