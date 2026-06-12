# Research: sources/linux/drivers/spi/spi-mt65xx.c

## Purpose

This file implements the MediaTek SPI controller driver for many MTK SoCs, including classic FIFO/DMA transfers and the newer IPM design with `spi-mem` support. It exposes a Linux SPI host through `platform_driver` probing and adapts controller behavior through per-compatible capability flags for pad selection, enhanced timing, 36-bit DMA addresses, clock lifetime quirks, and SPI memory operations.

## Important APIs/Data Structures

The central private object is `struct mtk_spi`, which stores MMIO base, clock handles, current transfer state, scatterlist/DMA cursor state, optional pad-select table, QoS request, and SPI-MEM DMA/completion state. `struct mtk_spi_compatible` describes SoC capabilities such as `need_pad_sel`, `must_tx`, `enhance_timing`, `dma_ext`, `no_need_unprepare`, and `ipm_design`; the OF match table maps compatible strings to these descriptors.

The SPI core hooks are `mtk_spi_prepare_message()`, `mtk_spi_unprepare_message()`, `mtk_spi_set_cs()`, `mtk_spi_transfer_one()`, `mtk_spi_can_dma()`, `mtk_spi_setup()`, and `mtk_spi_set_hw_cs_timing()`. When `ipm_design` is enabled the controller also registers `mtk_spi_mem_ops`, with `adjust_op_size`, `supports_op`, and `exec_op`, plus `mtk_spi_mem_caps` advertising per-operation frequency.

Register programming is wrapped by helpers such as `mtk_spi_reset()`, `mtk_spi_hw_init()`, `mtk_spi_prepare_transfer()`, `mtk_spi_setup_packet()`, `mtk_spi_setup_dma_addr()`, and `mtk_spi_enable_transfer()`.

## Control Flow

Probe allocates a SPI host, selects capabilities from device-tree match data, configures mode bits and flags, reads optional `mediatek,pad-select`, maps registers, obtains IRQ and clocks, enables clocks long enough to sample `spi_clk_hz`, sets DMA segment and address masks, installs a threaded interrupt handler, enables runtime PM, and registers the controller.

For normal messages, `prepare_message` initializes hardware for the target device: mode polarity/phase, bit order, endian settings, interrupt enables, CS polarity/sample selection, pad select, tick delay, and CS timing. `transfer_one` configures IPM half/full-duplex direction and data bus width when needed, then chooses DMA for aligned transfers larger than 32 bytes or FIFO otherwise. FIFO transfers write up to 32 bytes to TX registers and are advanced by the threaded IRQ. DMA transfers set command DMA bits, seed TX/RX scatterlist cursors, program packet length/loop and DMA addresses, then rely on the IRQ thread to advance scatterlist fragments until completion.

The hard IRQ records pause/idle state from `SPI_STATUS0_REG`. For `spi-mem` operations it completes `spimem_done`; otherwise it wakes the threaded handler. The threaded handler drains RX FIFO for PIO transfers, queues the next chunk, or advances DMA scatterlist state and finalizes the current transfer when both sides are exhausted.

`mtk_spi_mem_exec_op()` resets and initializes the controller, builds an opcode/address/dummy/data TX bounce buffer, maps TX and optional RX buffers for DMA, programs IPM command/address lengths, no-data flag, pin mode, half-duplex direction, packet setup, and DMA registers, starts transfer, waits for completion with a clock-derived timeout, unmaps/copies bounce buffers, and clears SPI-MEM state.

## Dependencies

The driver depends on the Linux SPI controller and SPI-MEM frameworks, platform device probing, device tree match data, runtime/system PM, clock framework, DMA mapping/scatterlist helpers, IRQ completions/threaded IRQs, GPIO descriptors, pinctrl PM helpers, CPU latency QoS, and MMIO accessors. It uses optional `hclk`, several named clocks (`parent-clk`, `sel-clk`, `spi-clk`, `hclk`), and device tree properties for pad selection.

## Integration Points

Device-tree compatibles include `mediatek,spi-ipm`, `mediatek,mt2701-spi`, `mediatek,mt2712-spi`, `mediatek,mt6589-spi`, `mediatek,mt6765-spi`, `mediatek,mt6991-spi`, `mediatek,mt7622-spi`, `mediatek,mt7629-spi`, `mediatek,mt8135-spi`, `mediatek,mt8173-spi`, `mediatek,mt8183-spi`, `mediatek,mt8192-spi`, and `mediatek,mt6893-spi`. It integrates with SPI child devices through hardware or GPIO chip select, with SPI memory clients only on IPM-capable variants, and with PM by enabling `host->auto_runtime_pm`.

## Risks

DMA eligibility tests cast both TX and RX buffer pointers even when one side is absent; NULL modulo alignment works numerically, but transfer semantics rely on SPI core behavior and this driver's `must_tx` flag for some variants. Packet splitting around 1024-byte classic and 64 KiB IPM limits is stateful; off-by-one mistakes would surface as partial DMA completions or hung transfers. The SPI-MEM path allocates DMA bounce buffers and handles unaligned RX with a second allocation, so error unwinding and timeout paths are sensitive. Clock lifetime differs for `no_need_unprepare`, making PM regressions SoC-specific. Hardware CS timing conversion depends on `spi_clk_hz` and clamps silently to register field sizes.

## Test/Build Signals

Build coverage comes from compiling the platform driver with SPI, SPI-MEM, DMA, PM, IRQ, and MediaTek device tree configurations enabled. Runtime signals include successful `spi_register_controller()`, IRQ completions without `spi-mem transfer timeout`, correct DMA mask selection for 32-bit versus 36-bit variants, valid `mediatek,pad-select` length matching `num_chipselect`, and suspend/resume or runtime PM cycling clocks without transfer failures.
