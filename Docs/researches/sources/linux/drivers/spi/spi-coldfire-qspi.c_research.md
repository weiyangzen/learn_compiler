# Research: sources/linux/drivers/spi/spi-coldfire-qspi.c

## Purpose
Implements the Freescale/Motorola ColdFire queued SPI controller. It programs the QSPI command, TX, and RX RAMs, manages board-specific chip-select callbacks, and supports runtime/system PM around the QSPI clock.

## Important APIs/Data Structures
`struct mcfqspi` stores MMIO base, IRQ, clock, platform chip-select control, and a wait queue. It relies on platform data (`struct mcfqspi_platform_data` and `struct mcfqspi_cs_control`) from ColdFire headers. Key callbacks are `mcfqspi_setup()`, `mcfqspi_set_cs()`, and `mcfqspi_transfer_one()`.

## Control Flow
Probe requires platform data and CS-control hooks, maps registers, gets IRQ and `qspi_clk`, runs optional CS setup, initializes the wait queue, configures the SPI host, enables runtime PM, and registers. Each transfer programs QMR with master mode, bits-per-word, CPOL/CPHA, and baud divisor, enables completion interrupts, and then calls the 8-bit or 16-bit transfer helper. The helpers fill command/TX RAM, start SPE, wait until hardware clears SPE, drain RX RAM, and refill in ping-pong chunks for transfers longer than the 16-entry queue. The IRQ clears SPIF and wakes the wait queue.

## Dependencies
Depends on ColdFire architecture headers, platform data, IRQs, clocks, runtime PM, MMIO accessors, wait queues, and SPI controller APIs.

## Integration Points
Registers as platform driver `mcfqspi`. Board files must provide bus number, chip-select count, and CS-control callbacks; the driver does not use DT parsing here.

## Risks
Missing or incorrect platform data prevents probe. Transfer waits use `wait_event()` without a timeout, so hardware or IRQ failure can hang the caller. The fallback no-TX path in the 8-bit/16-bit helpers must match requested count exactly; queue chunking and RX offset toggling are subtle. Clock disable/enable paths must match runtime PM state.

## Test/Build Signals
Build on ColdFire with QSPI platform data and PM enabled. Runtime checks should cover CS setup/teardown, 8- and 16-bit transfers, transfers under and over 16 queue entries, RX-only/TX-only, CPOL/CPHA/CS_HIGH modes, suspend/resume, runtime suspend/resume, and remove disabling hardware by resetting QMR baud state.
