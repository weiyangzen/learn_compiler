# Research: sources/linux/drivers/spi/spi-tegra20-sflash.c

## Purpose
`spi-tegra20-sflash.c` implements the NVIDIA Tegra20 serial flash SPI controller. It is a simpler PIO/FIFO-style SPI host for serial flash hardware, with interrupt-driven completion, runtime PM, and message-level transfer orchestration.

## Important APIs/Data Structures
`struct tegra_sflash_data` stores the device, host, spinlock, clock/reset, MMIO base, IRQ, current SPI device, position counters, word sizing, transfer direction, status snapshots, cached command/DMA-control registers, completion, and active transfer.

Key callbacks are `tegra_sflash_transfer_one_message()` and platform PM hooks. Helpers clear status, calculate chunk size up to the four-word FIFO depth, fill TX FIFO, drain RX FIFO, start CPU-based transfers through `SPI_DMA_CTL`, program command bits for mode/CS/word length/direction, and handle the IRQ.

## Control Flow
Probe matches `nvidia,tegra20-sflash`, allocates a host, configures CPOL/CPHA support and four chip selects, maps MMIO, requests IRQ, gets clock/reset, initializes completion and runtime PM, resets the controller, writes a default master/software-CS command register, and registers the SPI controller.

`tegra_sflash_transfer_one_message()` iterates transfers in a message. For each transfer it starts a controller chunk, waits up to one second for `xfer_completion`, checks captured TX/RX error status, updates `actual_length`, optionally toggles CS around `cs_change` delays, and finally restores the default command register. `tegra_sflash_start_transfer_one()` sets speed, resets current positions, computes current FIFO words, builds command fields for the first or later transfer, enables TX/RX directions, writes `SPI_COMMAND`, and starts the CPU path. The IRQ captures overflow/underflow flags, clears status, and calls `handle_cpu_based_xfer()`, which drains RX, advances positions, completes when done, or starts the next FIFO chunk.

## Dependencies
The driver depends on SPI core, platform/OF matching, MMIO, IRQs, clocks, reset control, completions, spinlocks, runtime PM, and system sleep PM. It does not request DMAengine channels despite using DMA-control register naming for FIFO transfer control.

## Integration Points
It registers platform driver `spi-tegra-sflash`, compatible `nvidia,tegra20-sflash`, and exposes a SPI host with CPOL/CPHA mode bits, four chip selects, `transfer_one_message`, and runtime PM. It expects a controller clock, `"spi"` reset, one IRQ, and optional `spi-max-frequency`.

## Risks
This source snapshot has a duplicated `else` in `tegra_sflash_start_cpu_based_transfer()`, which is a direct build-risk signal. `SPI_FIFO_EMPTY` is defined using `SPI_TX_EMPTY` and `SPI_RX_EMPTY`, while the visible status bits are named `SPI_TXF_EMPTY` and `SPI_RXF_EMPTY`; this macro mismatch is another build-risk signal if referenced. The controller FIFO is only four words deep, making interrupt latency important. Error recovery resets hardware in IRQ context but does not reinitialize all cached command state until later transfer setup. Only CPOL/CPHA mode bits are advertised, so CS polarity and advanced width features are unavailable here.

## Test/Build Signals
Build tests should catch the duplicated branch and FIFO macro naming. Runtime tests should cover small flash command/data transfers, RX-only and TX-only chunks across FIFO boundaries, IRQ timeout, FIFO underflow/overflow reset paths, `cs_change` delay behavior, clock rate changes per transfer, runtime PM clock gating, and system suspend/resume restoring `SPI_COMMAND`.
