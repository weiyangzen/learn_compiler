# Research: sources/linux/drivers/spi/spi-fsl-qspi.c

## Purpose
`spi-fsl-qspi.c` implements the Freescale/NXP QuadSPI controller as a `spi-mem` host. It executes memory operations by dynamically programming one LUT sequence, using IP commands for small transfers and AHB-mapped reads for larger reads.

## Important APIs/Data Structures
`struct fsl_qspi` stores controller MMIO base, AHB memory mapping, devtype data, operation mutex, transfer completion, reset control, clocks, PM QoS request, device pointer, selected chip select, and memory-map physical base. `struct fsl_qspi_devtype_data` describes FIFO sizes, invalid master ID, AHB buffer size, optional SFA region size, quirks, and register endianness. The `spi_controller_mem_ops` table provides `adjust_op_size`, `supports_op`, `exec_op`, and `get_name`.

## Control Flow
Probe allocates a SPI host, maps `"QuadSPI"` and `"QuadSPI-memory"` resources, gets optional reset and two clocks, enables clocks, deasserts reset, requests IRQ, installs memory ops/caps, runs default hardware setup, registers cleanup actions, and registers the controller. Default setup resets and disables the module, clears DDR sampling bits, configures AHB buffers, region boundaries, BFGENCR, RBCT, interrupt status, and transfer-finished interrupt enable.

For each memory op, `supports_op()` validates bus widths, LUT instruction count, dummy cycles, and FIFO/AHB size limits. `exec_op()` serializes with a mutex, waits for idle, selects the memory and adjusts clock rate, programs SFAR, clears FIFOs and pointers, invalidates buffer masters, writes the LUT, optionally fills TX FIFO, then either reads through the AHB mapping or starts an IP command and waits for completion. It invalidates the AHB buffer after each op.

## Dependencies
The driver depends on clocks, reset controls, MMIO, IRQ completion, mutexes, OF platform resources, PM QoS for a wait-mode quirk, and the SPI memory framework.

## Integration Points
OF compatibles select devtype quirks for Vybrid, i.MX6/7, Layerscape, and Spacemit K1. The controller exposes four chip selects and per-operation frequency support. `get_name()` preserves old MTD partition naming when there is one flash child.

## Risks
The single mutable LUT entry means all operations must remain serialized. Quirk handling changes endianness, clock multiplier, TX FIFO padding, wait-mode QoS, AHB address offsets, TDH clearing, and clock-disable behavior. Large reads use AHB buffers and require invalidation to avoid stale data. Operation limits reject unsupported dummy cycles, widths, and unaligned large RX sizes.

## Test/Build Signals
Build requires SPI MEM support. Runtime checks include IRQ completion within one second, successful LUT lock/unlock, correct flash naming, and no stale reads after erase/program. Tests should cover 1/2/4-bit commands, reads crossing the RXFIFO/AHB threshold, writes near TXFIFO limit, per-op clock changes, all selected compatibles with quirks, suspend/resume default setup, and multi-chip-select operation.
