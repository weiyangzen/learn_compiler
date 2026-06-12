# Research: sources/linux/sound/soc/codecs/rt5514-spi.h

## Purpose

`rt5514-spi.h` is the shared interface between the RT5514 I2C codec driver and the RT5514 SPI DSP transport driver. It defines SPI buffer sizing, DSP voice-buffer registers, IRQ status bit, SPI command IDs, and the exported burst read/write prototypes.

## Important APIs and Data Structures

`RT5514_SPI_BUF_LEN` defines a 240-byte transfer chunk size. `RT5514_BUFFER_VOICE_BASE`, `RT5514_BUFFER_VOICE_LIMIT`, and `RT5514_BUFFER_VOICE_WP` identify DSP circular-buffer metadata registers. `RT5514_IRQ_CTRL` and `RT5514_IRQ_STATUS_BIT` support DSP interrupt/status polling. The SPI command enum names 16-bit, 32-bit, and burst read/write opcodes.

The callable API is `rt5514_spi_burst_read(unsigned int addr, u8 *rxbuf, size_t len)` and `rt5514_spi_burst_write(u32 addr, const u8 *txbuf, size_t len)`.

## Control Flow

The header has no executable flow. It determines how `rt5514-spi.c` constructs SPI commands and how `rt5514.c` accesses firmware/calibration memory through the SPI helper functions.

## Dependencies

The prototypes require kernel integer types and `size_t`/`u8`/`u32` definitions from including kernel headers. The header is included by both the SPI implementation and conditionally by `rt5514.c`.

## Integration Points

`rt5514-spi.c` implements the declarations and uses the register constants for PCM buffer streaming. `rt5514.c` uses the burst functions when the SPI driver is enabled to load `rt5514_dsp_fw1.bin` and `rt5514_dsp_fw2.bin` and to read PLL3 calibration data.

## Risks

The buffer length and command constants are protocol-critical. Callers must supply buffers and lengths compatible with the implementation's 8-byte byte reordering assumptions. The header does not provide stubs for the disabled-SPI case; `rt5514.c` guards calls with `IS_ENABLED(CONFIG_SND_SOC_RT5514_SPI)`.

## Test and Build Signals

Successful builds of both `rt5514-spi.c` and `rt5514.c` validate interface compatibility. Runtime signals include correct DSP circular-buffer metadata reads, firmware burst writes, and IRQ status polling through the shared register constants.
