# Research: sources/linux/drivers/spi/spi-zynq-qspi.c

## Purpose
This file implements the Xilinx Zynq QSPI controller as a SPI memory controller. It exposes `spi-mem` operations, configures the Zynq QSPI flash interface mode, and uses FIFO interrupts to sequence command, address, dummy, and data phases.

## Important APIs/Data Structures
`struct zynq_qspi` stores device and register pointers, reference and APB clocks, IRQ, active TX/RX buffers and byte counters, and a completion used for phase completion. Register definitions cover QSPI config/status/interrupt/enable/TX/RX thresholds, linear adapter configuration, and FIFO data register variants for 1- to 4-byte writes.

Important callbacks include `zynq_qspi_supports_op()`, `zynq_qspi_exec_mem_op()`, `zynq_qspi_setup_op()`, `zynq_qspi_irq()`, `zynq_qspi_probe()`, and `zynq_qspi_remove()`.

## Control Flow
Probe allocates a SPI controller, maps registers, enables `pclk` and `ref_clk`, requests the IRQ, reads optional `num-cs` with a maximum of two chip selects, sets dual/quad TX/RX mode bits, installs SPI MEM ops and per-operation frequency capability, initializes hardware, and registers the controller.

Hardware initialization disables the controller and interrupts, disables linear mode while enabling dual-memory mode if needed, drains RX FIFO, clears interrupts, enables manual chip select and flash-interface mode, sets 32-bit FIFO width, configures RX/TX thresholds, and enables the controller.

Each `spi_mem_op` selects the chip, configures CPOL/CPHA and baud divisor, then runs each non-empty phase separately. Command, address, dummy, and data phases set TX/RX pointers and byte counters, fill the TX FIFO, enable RX/TX interrupts, and wait up to one second for the completion. The IRQ acknowledges status, drains RX FIFO, refills TX FIFO while TX bytes remain, disables RX/TX interrupts when both TX and RX counters reach zero, and completes the phase.

## Dependencies
The driver depends on platform/OF, clock framework, IRQs, completions, MMIO relaxed accessors, SPI MEM APIs, and memory allocation for dummy phase buffers.

## Integration Points
It binds to `xlnx,zynq-qspi-1.0`. The controller supports up to two chip selects, dual/quad bus-width mode bits, `spi_controller_mem_ops`, and `spi_controller_mem_caps.per_op_freq`. It only supports SPI memory operations with at most three address bytes through `zynq_qspi_supports_op()`.

## Risks
The driver is SPI MEM only and rejects operations with more than three address bytes, limiting larger flash addressing unless upper layers use compatible command shapes. Each phase waits with a fixed one-second timeout. Dummy phase allocation can fail independently after command/address phases may already have run. Chip-select deassertion happens at the end even if an earlier phase timed out, but intermediate errors do not immediately skip all subsequent phase setup in every case. Requested speeds are rounded down by divisor selection and constrained by the reference clock.

## Test/Build Signals
Build coverage needs SPI MEM, OF platform, clocks, and IRQ support. Runtime signals include successful clock enablement, controller registration, SPI NOR probing with supported address width, command/address/data phase completions, dual/quad read and write behavior where supported by the flash, timeout handling when IRQs are missing, and controller disable on remove.
