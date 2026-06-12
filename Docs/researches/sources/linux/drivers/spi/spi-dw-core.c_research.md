# Research: sources/linux/drivers/spi/spi-dw-core.c

## Purpose
Provides the reusable Synopsys DesignWare SPI core used by MMIO/PCI/platform glue drivers. It implements controller registration, FIFO PIO transfers, IRQ/polling paths, optional DMA integration, SPI memory operations for native CS, target-mode abort, debugfs, and suspend/resume helpers.

## Important APIs/Data Structures
`struct dw_spi_chip_data` caches per-device `CTRLR0` mode bits and RX sample delay. The main exported APIs are `dw_spi_set_cs()`, `dw_spi_check_status()`, `dw_spi_update_config()`, `dw_spi_add_controller()`, `dw_spi_remove_controller()`, `dw_spi_suspend_controller()`, and `dw_spi_resume_controller()`. Internal flow uses `dw_writer()`, `dw_reader()`, `dw_spi_transfer_one()`, `dw_spi_exec_mem_op()`, and `dw_spi_hw_init()`.

## Control Flow
Glue code fills `struct dw_spi` and calls `dw_spi_add_controller()`. The core allocates host or target mode, initializes hardware, requests IRQ, sets up optional memory ops, controller callbacks, DMA, and registers the SPI controller. Device setup allocates chip data and converts `rx-sample-delay-ns` into cycles. For normal transfers, `transfer_one` prepares lengths and buffers, disables the chip, programs `CTRLR0/CTRLR1`, updates baud and sample delay, starts DMA, polling, or IRQ FIFO service, then finalizes on completion/error. SPI memory ops build a command buffer, program EEPROM-read or TX-only mode, disable preemption/IRQs during native-CS write-then-read, wait for idle, and restore CS.

## Dependencies
Depends on `spi-dw.h`, SPI core, SPI memory APIs, IRQs, DMA mapping, optional DMA ops supplied by glue, debugfs, device properties, MMIO accessors, preemption/IRQ control, and OF/property helpers.

## Integration Points
Used by DesignWare-specific glue drivers such as MMIO/PCI front ends. It exports symbols in namespace `SPI_DW_CORE`, consumes `struct dw_spi` capabilities and hooks, and may install `spi_controller_mem_ops` when no custom memory implementation exists.

## Risks
Native CS behavior is fragile because DW APB SSI can deassert CS when the TX FIFO empties; the memory path disables local IRQs and still depends on CPU/bus speed. FIFO depth and DFS capability are runtime-detected and hardware-version-sensitive. DMA callbacks and core PIO state share transfer counters. Error handling resets the chip, which can affect in-flight messages.

## Test/Build Signals
Build glue users plus the core with and without DMA/debugfs. Runtime validation should cover FIFO-depth detection, IRQ and polling transfers, DMA transfers, 4-32 bit frames where supported, RX sample delay property, target mode, spi-mem read/write/register ops on native and GPIO CS, suspend/resume, and debugfs register snapshots.
