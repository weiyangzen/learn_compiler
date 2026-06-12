# Research: sources/linux/drivers/spi/spi-zynqmp-gqspi.c

## Purpose
This file implements the Xilinx Zynq UltraScale+ MPSoC and Versal Generic QSPI controller in host mode. It exposes SPI memory operations, programs the controller's generic FIFO command stream, supports single/dual/quad bus widths, uses RX DMA for aligned larger reads, and integrates runtime/system power management.

## Important APIs/Data Structures
`struct zynqmp_qspi` stores the SPI controller, MMIO base, clocks, IRQ, device, active buffers and counters, generic FIFO chip-select/bus masks, DMA receive state and mapped address, current FIFO entry, IO-vs-DMA mode, completion, operation mutex, current speed, and tap-delay capability. `struct qspi_platform_data` carries compatible-specific quirks such as Versal tap-delay register availability.

Important callbacks are `zynqmp_qspi_exec_op()`, `zynqmp_qspi_setup_op()`, `zynqmp_qspi_irq()`, `zynqmp_qspi_probe()`, `zynqmp_qspi_remove()`, and PM hooks for runtime and system suspend/resume. Key helpers include `zynqmp_qspi_init_hw()`, `zynqmp_qspi_config_op()`, `zynqmp_qspi_chipselect()`, `zynqmp_qspi_fillgenfifo()`, `zynqmp_qspi_setuprxdma()`, and `zynqmp_process_dma_irq()`.

## Control Flow
Probe allocates a managed SPI host, records Versal tap-delay quirks from OF match data, maps registers, gets and enables `pclk` and `ref_clk`, initializes completion and mutex, enables runtime PM with autosuspend, initializes the controller at half the reference-clock speed, requests the IRQ, sets a 44-bit DMA mask, reads `num-cs` with a maximum of two, installs SPI MEM ops and per-operation frequency capability, enables auto runtime PM, registers the controller, and autosuspends the device.

Hardware initialization selects generic QSPI mode, clears controller and DMA interrupts, disables the controller, programs manual generic-FIFO start mode, little-endian FIFO access, write-protect hold, CPOL/CPHA, baud divider, tap delays, FIFO resets/thresholds, default lower CS/lower bus target, DMA reset values, and finally enables the controller.

Each SPI memory operation is serialized by `op_lock`. The driver configures speed and tap delays, asserts chip select through generic FIFO entries, then emits command, address, dummy, and data phases. TX phases fill generic FIFO entries and TX FIFO, start the generic FIFO, enable TX/generic FIFO interrupts, and wait for completion. RX data phases try DMA for aligned reads of at least eight bytes, otherwise use IO mode; DMA completion may switch back to IO mode for trailing unaligned bytes. The IRQ path clears status, services TX-not-full, DMA-done, RX FIFO, and generic-FIFO-empty events, and completes when both transfer and receive counters are zero and terminal interrupt bits are observed.

## Dependencies
The driver depends on platform/OF, clock framework, runtime PM, system PM, SPI MEM APIs, IRQs, completions, mutexes, DMA mapping with a 44-bit mask, relaxed MMIO accessors, and ZynqMP firmware tap-delay APIs for non-Versal platforms.

## Integration Points
It binds to `xlnx,zynqmp-qspi-1.0` and `xlnx,versal-qspi-1.0`. The controller exposes CPOL/CPHA plus dual/quad TX/RX mode bits, 8-bit words, up to two chip selects, `spi_controller_mem_ops`, per-operation frequency support, and `auto_runtime_pm`. Versal uses direct tap-delay MMIO, while ZynqMP uses firmware-assisted tap-delay bypass control.

## Risks
The driver has complex sequencing across generic FIFO commands, TX/RX FIFOs, DMA destination interrupts, and runtime PM; missed interrupt masks or stale mode state can hang a phase until timeout. DMA is only used for aligned RX buffers of at least eight bytes and leaves trailing bytes for IO mode, so mixed-mode reads need careful testing. Timeout computation divides by `bits * speed_hz`, so operation bus width and configured speed must be valid. Chip-select operations are themselves generic FIFO commands with a one-second busy wait. Runtime PM error paths must keep clocks and PM state balanced.

## Test/Build Signals
Build coverage needs SPI MEM, OF platform, clocks, runtime PM, DMA mapping, IRQs, and ZynqMP firmware support where applicable. Runtime signals include successful probe on both ZynqMP and Versal compatibles, correct `num-cs` validation, SPI NOR probing, single/dual/quad command/data phases, aligned DMA reads and unaligned IO reads, tap-delay changes across speed ranges, autosuspend/resume operation, system suspend/resume with controller re-enable, and no transfer timeout or DMA mapping errors.
