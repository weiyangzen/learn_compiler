# Research: sources/linux/drivers/spi/spi-imx.c

## Purpose
NXP/Freescale i.MX SPI controller driver covering multiple CSPI/ECSPI generations. It supports host and selected target modes, PIO/polling/DMA transfer paths, runtime PM, pinctrl sleep/default handling, and many SoC-specific register layouts.

## Important APIs/Data Structures
- `struct spi_imx_data` is the runtime controller state: MMIO, clocks, current transfer counters, dynamic burst state, target flags, DMA completions/packages, and selected `spi_imx_devtype_data`.
- `struct spi_imx_devtype_data` provides per-generation function pointers for interrupt control, message/transfer preparation, trigger, RX availability, reset, optional watermark setup, disable, FIFO size, DMA/target capability, and devtype.
- Generated buffer helpers handle 8/16/32-bit PIO RX/TX, plus byte-swapping paths for dynamic bursts.
- Module parameters: `use_dma` and `polling_limit_us`.

## Control Flow
- `spi_imx_probe()` matches SoC data from DT, allocates host or target controller, reads `fsl,spi-rdy-drctl` and `num-cs`, maps MMIO, requests IRQ, enables clocks, initializes runtime PM, optionally requests SDMA, resets hardware, disables interrupts, and registers the controller.
- `spi_imx_prepare_message()` resumes runtime PM and calls the SoC-specific message preparation routine; unprepare autosuspends.
- `spi_imx_setupxfer()` selects bus speed, bits per word, dynamic burst versus fixed word helpers, DMA eligibility, RX-only state, and target-mode handlers before calling SoC-specific transfer setup.
- `spi_imx_transfer_one()` flushes RX FIFO, chooses target PIO, DMA with PIO fallback, short-transfer polling, or interrupt-driven PIO.
- PIO path fills TX FIFO with `spi_imx_push()`, drains RX in `spi_imx_isr()`, and completes via `xfer_done`.
- DMA path prepares one or two packages for ECSPI burst-length constraints, allocates bounce buffers, maps/unmaps DMA buffers, configures watermarks and bus widths, submits RX/TX descriptors, waits for completions, and copies trimmed RX data back.

## Dependencies
- Depends on OF/platform probing, clocks `ipg` and `per`, runtime PM, IRQ, DMA engine and `linux/dma/imx-dma.h`, pinctrl PM helpers, SPI core, and optional GPIO descriptors.
- Device-tree compatible table selects one of the i.MX1/i.MX21/i.MX27/i.MX31/i.MX35/i.MX51/i.MX53/i.MX6UL behavior tables.

## Integration Points
- Registers platform driver `spi_imx`.
- Exposes SPI mode bits based on controller generation, including CPOL/CPHA/CS_HIGH/NO_CS/MOSI_IDLE_LOW, optional LOOP/READY/RX_CPHA_FLIP/CS_WORD.
- Supports up to hardware native CS counts on ECSPI and GPIO chip selects through SPI core descriptors.
- Target mode is enabled by `spi-slave` only for SoCs whose devtype supports it.

## Risks
- The driver has many generation-specific register paths; changes to common transfer logic can regress older CSPI variants.
- DMA bounce-buffer logic is complex for unaligned lengths, byte order, word delay, and >512-byte ECSPI transfers.
- DMA fallback depends on `SPI_TRANS_FAIL_NO_START`; failures after start do not fall back to PIO.
- Target mode has hardware errata requiring controller disable after transfers.
- Timeout calculation uses transfer size and bus clock; invalid or very low effective clocks can produce misleading timeouts.

## Test/Build Signals
- Build requires SPI, OF, clock, PM, IRQ, and optional DMA support.
- Probe validation should cover each compatible devtype, clock acquisition, runtime PM setup, SDMA present/absent/deferred, and target-mode allocation.
- Runtime tests should cover PIO polling threshold, interrupt PIO, DMA aligned/unaligned, word delay, RX-only/TX-only/full-duplex, 1-32 bit words, CS_WORD, suspend/resume, and target abort.
