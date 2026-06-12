# Research: sources/linux/drivers/spi/spi-qup.c

## Purpose

This file implements the Qualcomm Universal Peripheral (QUP) SPI controller. It supports FIFO, block, and BAM/DMOV-style DMA transfer modes, controls QUP state transitions, handles interrupts, and integrates runtime/system PM with clocks, OPP scaling, and interconnect bandwidth voting.

## Important APIs/data structures

- `struct spi_qup` is controller-private state: MMIO base, device, core/interface clocks, ICC path, IRQ, FIFO/block sizes, current transfer, completion/error fields, bytes-per-word, buffer pointers/counters, QUP version flag, active I/O mode, DMA configs, and current bandwidth vote.
- Transfer mode helpers include `spi_qup_is_dma_xfer()`, `spi_qup_io_prep()`, `spi_qup_io_config()`, `spi_qup_do_pio()`, and `spi_qup_do_dma()`.
- FIFO/block helpers include `spi_qup_read_from_fifo()`, `spi_qup_read()`, `spi_qup_write_to_fifo()`, and `spi_qup_write()`.
- DMA helpers include `spi_qup_init_dma()`, `spi_qup_can_dma()`, `spi_qup_prep_sg()`, `spi_qup_dma_done()`, `spi_qup_dma_terminate()`, and `spi_qup_release_dma()`.
- SPI controller hooks are `spi_qup_transfer_one()` and, on newer QUP versions, `spi_qup_set_cs()`.

## Control flow

Probe maps registers, obtains IRQ, clocks, ICC path, optional max frequency, and optional OPP table. It allocates a SPI controller, sets chip-select count and SPI capabilities, initializes DMA if channels are available, identifies QUP version from OF match data, enables clocks, reads FIFO/block sizing from `QUP_IO_M_MODES`, resets and initializes hardware registers, requests the IRQ, enables runtime PM, and registers the controller.

For each transfer, `spi_qup_transfer_one()` calls `spi_qup_io_prep()` to set OPP rate, bytes-per-word, word count, and mode selection. FIFO mode is used for small transfers, DMA mode for DMA-mapped transfers, and block mode otherwise. `spi_qup_io_config()` resets QUP, programs counts, input/output modes, SPI mode bits, loopback/high-speed settings, bits-per-word, and DMA service masks. PIO mode transitions through RESET/RUN/PAUSE/RUN and relies on IRQ service flags to move FIFO data. DMA mode chunks SG lists to `SPI_MAX_XFER`, configures QUP, starts RX/TX DMA descriptors, and waits for completion.

The IRQ handler acknowledges QUP and SPI errors, records the first error, services PIO input/output flags, completes when data is no longer pending, and completes on max input done or errors. After transfer, the core resets QUP, returns any latched error, and terminates DMA on failure.

PM runtime enables clock auto-gating, disables clocks, and drops ICC bandwidth on suspend; resume re-enables clocks and disables auto-gating. System sleep wraps SPI controller suspend/resume and hardware reset.

## Dependencies

The driver depends on platform MMIO/IRQ resources, clocks, OPP framework, interconnect framework, DMA engine, SPI core internals for DMA mapping state, runtime/system PM, OF match data, and Qualcomm QUP register semantics.

## Integration points

- Registered as platform driver `"spi_qup"` with OF compatibles `"qcom,spi-qup-v1.1.1"`, `"qcom,spi-qup-v2.1.1"`, and `"qcom,spi-qup-v2.2.1"`.
- Exposes up to four chip selects and 4- to 32-bit words.
- Uses SPI core DMA mapping through `host->can_dma`, `dma_alignment`, and `max_dma_len`.
- Uses ICC voting proportional to SPI speed and OPP rate setting for the core clock.

## Risks

- QUP state transitions are timing-sensitive and can fail if `QUP_STATE_VALID` does not settle.
- DMA and PIO modes have different count register requirements, especially for non-v1 BAM transfers.
- SG chunking is limited by `SPI_MAX_XFER`; bad length accounting can truncate transfers.
- v1 hardware disables one overrun interrupt and has stricter DMA block-size alignment requirements.
- Runtime PM must coordinate clock/ICC state with SPI controller activity.

## Test/build signals

Build requires SPI, DMA, OPP, ICC, OF, PM, and Qualcomm platform support. Runtime signals include logged FIFO/block sizes, successful reset state entry, DMA channel acquisition or graceful PIO-only operation, no QUP/SPI error flags during transfers, transfer completion before calculated timeout, and working runtime/system suspend-resume.
