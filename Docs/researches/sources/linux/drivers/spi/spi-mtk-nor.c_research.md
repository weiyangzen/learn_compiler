# Research: sources/linux/drivers/spi/spi-mtk-nor.c

## Purpose

This file implements a MediaTek SPI NOR controller driver that exposes both SPI-MEM operations and a narrow fallback SPI message path. It optimizes common NOR reads through PIO or DMA, supports page program through buffered/unbuffered hardware modes, and handles SoC-specific DMA address width and extra dummy-bit timing.

## Important APIs/Data Structures

`struct mtk_nor_caps` describes per-SoC DMA address width and an `extra_dummy_bit` quirk. `struct mtk_nor` stores controller/device pointers, MMIO base, coherent bounce buffer and DMA address, four clock handles, SPI frequency, write-buffer state, optional IRQ completion, high-DMA flag, and caps pointer.

The SPI-MEM interface is `mtk_nor_mem_ops`: `mtk_nor_adjust_op_size()`, `mtk_nor_supports_op()`, and `mtk_nor_exec_op()`. Important helpers include `mtk_nor_match_read()`, `mtk_nor_match_prg()`, `mtk_nor_set_addr()`, `mtk_nor_setup_bus()`, `mtk_nor_dma_exec()`, `mtk_nor_read_dma()`, `mtk_nor_read_pio()`, `mtk_nor_pp_buffered()`, `mtk_nor_pp_unbuffered()`, and `mtk_nor_spi_mem_prg()`.

## Control Flow

Probe maps registers, obtains `spi`, `sf`, optional `axi`, and optional `axi_s` clocks, retrieves SoC caps, sets DMA mask, allocates a SPI host, configures SPI-MEM hooks and mode bits, allocates an aligned coherent bounce buffer, enables clocks, initializes controller registers, optionally requests a DMA-complete IRQ, enables runtime PM, registers the controller, and releases the runtime PM reference.

`supports_op` first applies default SPI-MEM checks, then accepts command buswidth 1, common 3-byte/4-byte addressed NOR reads matching hardware dummy-cycle constraints, simple data-out writes, or smaller register-program operations that fit the PRGDATA/SHIFT register windows. `adjust_op_size` caps read and program sizes to the hardware DMA, page program, alignment, and PRG register limits.

`exec_op` routes no-data or nonstandard commands to `mtk_nor_spi_mem_prg()`. Addressed data-out writes set address and opcode, then use 128-byte buffered page program when possible or single-byte unbuffered write otherwise. Matching data-in reads disable the write buffer, set bus width registers, then use one-byte PIO or DMA. DMA reads use direct mapping for aligned caller buffers and a coherent bounce buffer for unaligned reads; failures trigger a controller reset and one retry.

Fallback `transfer_one_message` packs all SPI transfers into PRGDATA registers, starts a program command, then copies SHIFT register bytes back into RX buffers before finalizing the message.

## Dependencies

The driver depends on SPI-MEM, platform device/OF matching, DMA mask and DMA mapping APIs, coherent DMA allocation, completion and IRQ helpers, runtime/system PM, common clocks, MMIO polling, and optional 36-bit DMA register programming.

## Integration Points

Device-tree compatibles are `mediatek,mt8173-nor`, `mediatek,mt8186-nor`, and `mediatek,mt8192-nor`. The SPI controller has one chip select and exposes dual/quad RX and TX mode bits. Runtime PM is integrated through `ctlr->auto_runtime_pm`, and system suspend/resume is implemented via `pm_runtime_force_suspend()`/`pm_runtime_force_resume()` followed by controller reinitialization.

## Risks

The operation matcher is intentionally narrow and strongly tied to NOR command templates and dummy-cycle counts. DMA reads depend on 16-byte alignment and a bounce buffer; address or length misalignment reduces operations to single-byte reads or bounce transfers. The IRQ is optional, so timeout behavior differs between interrupt and polling configurations. There is a duplicated `mtk_nor_dma_exec()` call in the bounce read path, which is either intentional hardware settling or a potential performance/behavior risk. Register-window fallback operations are limited to very small messages and return `-EINVAL` for oversized direct `exec_op` calls to avoid repeated SPI-MEM fallback attempts.

## Test/Build Signals

Build coverage requires SPI-MEM, platform OF, DMA, PM, and MediaTek clock definitions. Runtime signals include `spi frequency` probe logging, successful DMA mask selection for 32-bit/36-bit SoCs, no `command timeout` or `dma read timeout` errors, correct operation with and without an IRQ, successful runtime suspend/resume clock cycling, and NOR flash reads/writes through SPI-MEM using 1-1-1, dual, and quad read templates.
