# Research: sources/linux/drivers/spi/spi-tegra20-slink.c

## Purpose
`spi-tegra20-slink.c` implements the NVIDIA Tegra20/Tegra30 SLINK SPI controller. It supports PIO and DMA chunking, packed FIFO transfers for 8/16-bit words, controller-specific CS hold-time support, runtime PM, OPP clock-rate programming, and standard SPI message prepare/transfer/unprepare callbacks.

## Important APIs/Data Structures
`struct tegra_slink_chip_data` records SoC capabilities such as CS hold time. `struct tegra_slink_data` stores device/host, SoC data, spinlock, clock/reset, MMIO/physical base, IRQ, transfer positions, packing metadata, DMA channel/buffer/descriptors, status registers, command/DMA-control caches, completion, and active transfer.

Key callbacks are `tegra_slink_setup()`, `tegra_slink_prepare_message()`, `tegra_slink_transfer_one()`, and `tegra_slink_unprepare_message()`. Helper groups manage status clearing, packed-size calculation, FIFO fill/drain, DMA buffer packing/unpacking, DMA initialization and completion, transfer start, and IRQ-thread dispatch.

## Control Flow
Probe obtains SoC match data, allocates a managed SPI host, configures mode bits and callbacks, maps MMIO, acquires clock/reset, initializes the Tegra OPP table, allocates RX/TX DMA resources, enables runtime PM, resets the hardware, requests a threaded IRQ, writes default command registers, registers the controller, and autosuspends.

Setup updates CS polarity in the default command under lock. Message preparation clears status and builds command registers for CS selection, software CS assertion, SPI mode, and clock idle level. Each transfer sets an OPP rate of `speed * 4`, calculates packing/chunking, programs command2 before command to avoid chip-select glitches, then starts DMA when the chunk exceeds the 32-word FIFO or PIO otherwise. Completion is interrupt driven; CPU/DMA handlers copy data, advance positions, complete or launch the next chunk, and reset on error. Unprepare restores default command registers.

## Dependencies
The driver uses SPI core, platform/OF APIs, MMIO, IRQ threading, clocks, reset control, DMAengine, coherent DMA memory, completions, spinlocks, runtime PM, system sleep PM, Tegra common OPP initialization, and `dev_pm_opp_set_rate()`.

## Integration Points
OF compatibles are `nvidia,tegra30-slink` and `nvidia,tegra20-slink`. The host exposes CPOL, CPHA, CS_HIGH, four chip selects, runtime PM, and standard prepare/transfer/unprepare message callbacks. DMA channels named `rx` and `tx` are required by the current probe path.

## Risks
The source snapshot shows duplicated reads/assignments and a duplicated `val |= cs_pol_bit[...]` line in setup; the duplicated line appears inside the `if` path and may be harmless semantically but is a maintenance signal. In `handle_dma_based_xfer()` the error path asserts reset twice instead of deasserting after the delay, which could leave hardware in reset. Busy waits for TX FIFO full before starting DMA have no visible timeout. Packed-transfer length math is sensitive to tail bytes, especially when transfer length is not a multiple of four. Probe depends on DMA channel availability, so systems without DMA descriptors will fail instead of falling back to FIFO-only operation.

## Test/Build Signals
Build coverage should include Tegra20 and Tegra30 match data, OPP helpers, and DMAengine APIs. Runtime signals include PIO and DMA transfers, packed 8/16-bit words, unpacked larger word sizes, RX-only/TX-only/full-duplex paths, CS polarity and prepare/unprepare restoration, transfer timeout, DMA completion timeout, reset recovery, OPP rate changes, runtime suspend/resume, and system resume register replay.
