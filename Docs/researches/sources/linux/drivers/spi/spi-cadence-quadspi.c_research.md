# Research: sources/linux/drivers/spi/spi-cadence-quadspi.c

## Purpose
Implements the Cadence QSPI/OSPI flash controller as a `spi-mem` host. It targets memory-mapped NOR/NAND-style transactions rather than generic SPI message traffic, selecting STIG command mode, indirect SRAM mode, direct AHB/DAC mode, DMA-assisted reads, and platform-specific workarounds according to operation shape and compatible data.

## Important APIs/Data Structures
Key state is `struct cqspi_st`, which stores mapped controller/AHB windows, clocks, completions, DMA channel, current chip-select and clock, FIFO geometry, quirk flags, and per-CS flash data. `struct cqspi_flash_pdata` carries timing and max-frequency properties for each flash child. `struct cqspi_driver_platdata` supplies hardware capabilities, quirks, optional indirect-read DMA, and DMA status callbacks. The exported integration surface is `cqspi_mem_ops` with `exec_op`, `supports_op`, and `get_name`.

## Control Flow
Probe allocates a SPI host, parses controller and flash child DT properties, enables clocks/resets, maps controller and AHB windows, configures quirks, initializes FIFO/interrupt state, optionally requests DMA, and registers the controller. `cqspi_exec_mem_op()` guards removal with refcounts, resumes runtime PM, and calls `cqspi_mem_process()`. Each operation configures CS, baud, delays, read capture, and DTR state; small register commands use STIG `CMDCTRL`, larger reads use direct AHB, Versal external DMA, or indirect SRAM, and larger writes use direct AHB or indirect SRAM. IRQs complete indirect/DMA transfers.

## Dependencies
Depends on platform devices, OF child nodes, SPI memory APIs, clk bulk APIs, reset controls, runtime PM, completions, IRQs, DMA engine, MMIO accessors, and ZynqMP firmware mux selection for Versal OSPI DMA.

## Integration Points
The driver binds many compatibles including `cdns,qspi-nor`, TI, Intel, Xilinx/AMD Versal, StarFive, Pensando, Mobileye, and Renesas variants. It is consumed by `spi-mem` flash drivers through child `reg` nodes with Cadence timing properties and `spi-max-frequency`.

## Risks
Mode selection is quirk-heavy: wrong direct/indirect/DMA choice can break controller CS timing or flash status polling. DTR support only accepts coherent 8-8-8 transactions and excludes RZ/N1. Refcount removal gates prevent operations after teardown but must stay balanced. FIFO depth, watermark, trigger-address, DMA alignment, and APB/AHB hazard handling are hardware-sensitive.

## Test/Build Signals
Build coverage needs the Cadence QSPI driver and SPI memory stack, with optional DMA, PM, OF, and ZynqMP firmware paths. Runtime signals are successful probe, child flash enumeration, JEDEC/SPI-NOR reads, page program/erase with write-completion polling, indirect read/write timeouts, DMA completion, suspend/resume, and operation failures logged from `cqspi_exec_mem_op()`.
