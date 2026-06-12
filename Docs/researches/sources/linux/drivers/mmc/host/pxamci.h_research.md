# Research: sources/linux/drivers/mmc/host/pxamci.h

## Purpose
`pxamci.h` is the register map and bit-definition header for the PXA Multimedia Card Interface driver in `pxamci.c`. It names controller register offsets and interrupt/status/command/data control bits used to program clocks, commands, responses, FIFO access, DMA enablement, SDIO interrupts, and error handling.

## Important APIs and Data Structures
The file does not define functions or structures. Its key definitions include register offsets such as `MMC_STRPCL`, `MMC_STAT`, `MMC_CLKRT`, `MMC_CMDAT`, `MMC_RESTO`, `MMC_RDTO`, `MMC_BLKLEN`, `MMC_NOB`, `MMC_I_MASK`, `MMC_I_REG`, `MMC_CMD`, `MMC_ARGH`, `MMC_ARGL`, `MMC_RES`, `MMC_RXFIFO`, and `MMC_TXFIFO`. Bit groups include status bits (`STAT_*`), command attributes (`CMDAT_*`), SPI mode bits, partial-buffer signaling, interrupt bits (`END_CMD_RES`, `DATA_TRAN_DONE`, `SDIO_INT`, etc.), and `MMC_I_MASK_ALL`, which varies by PXA27x/PXA3xx configuration.

## Control Flow
This header has no runtime control flow. `pxamci.c` consumes the constants when stopping/starting the clock, building command attributes from MMC response/data flags, configuring block length/count and timeouts, masking/unmasking interrupts, reading responses, handling data completion, and selecting FIFO addresses for DMA slave configuration.

## Dependencies
The header depends only on compile-time configuration symbols `CONFIG_PXA27x` and `CONFIG_PXA3xx` to choose the interrupt mask width. It is included by `pxamci.c`, which supplies the MMIO accessors and controller logic.

## Integration Points
The integration boundary is the hardware ABI between the PXA MCI register block and the driver. DMA setup in `pxamci.c` uses `MMC_RXFIFO` and `MMC_TXFIFO`; interrupt management uses `MMC_I_MASK`, `MMC_I_REG`, and interrupt bit definitions; command submission uses `MMC_CMDAT`, `MMC_CMD`, and argument registers; response parsing uses `MMC_RES`.

## Risks
Incorrect bit definitions would directly break hardware programming. The conditional `MMC_I_MASK_ALL` must match the target SoC generation or unsupported interrupt bits may be unmasked or valid ones masked. Several registers are 16-bit or 8-bit by hardware comment but are accessed with `readl()`/`writel()` in the driver, so offsets and low-bit semantics must stay exact.

## Test and Build Signals
Build signal is successful inclusion by `pxamci.c` across PXA25x, PXA27x, and PXA3xx configurations. Runtime signals are indirect: correct IRQ masking, clock control, response parsing, FIFO DMA addresses, and command/data error decoding in the PXA MCI driver.
