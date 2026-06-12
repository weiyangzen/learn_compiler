# Research: sources/linux/drivers/spi/spi-tegra114.c

## Purpose
`spi-tegra114.c` implements NVIDIA Tegra114/Tegra124/Tegra210 SPI controller support. It provides a full SPI host with PIO and DMA transfer paths, packed FIFO modes for common word sizes, hardware and software chip-select control, per-device tap delay parsing, CS timing programming, threaded IRQ completion, and runtime/system PM.

## Important APIs/Data Structures
`struct tegra_spi_data` is the controller state: device, host, spinlock, clock/reset, MMIO base/physical address, IRQ, current transfer positions, packing metadata, DMA buffers/channels/descriptors, status registers, cached command and timing registers, completions, active transfer, and SoC data. `struct tegra_spi_soc_data` distinguishes controllers with an interrupt-mask register. `struct tegra_spi_client_data` stores optional TX/RX tap delays read from child device-tree nodes.

Core callbacks are `tegra_spi_setup()`, `tegra_spi_cleanup()`, `tegra_spi_transfer_one_message()`, and `tegra_spi_set_hw_cs_timing()`. Transfer helpers compute packing, fill/drain FIFOs, copy client buffers to/from coherent DMA buffers, start DMA or PIO, and handle IRQ-thread completion.

## Control Flow
Probe allocates a SPI host, reads max frequency and bus alias, configures mode bits and BPW range, maps registers, gets IRQ/clock/reset, initializes DMA channels and coherent buffers, enables runtime PM, resets hardware, writes default command state, requests a threaded IRQ, and registers the controller.

During setup, child tap delays are parsed, runtime PM is acquired, interrupt masks are cleared on Tegra210-style controllers, GPIO CS is driven inactive, and default command polarity/mode fields are updated. Message transfer loops each `spi_transfer`, prepares command state, chooses hardware CS for eligible single transfers or software CS otherwise, starts DMA when chunk size exceeds FIFO depth, waits for completion, checks error status, updates `actual_length`, and applies CS-change/delay rules.

IRQ top half snapshots FIFO error status and clears hardware status. IRQ thread dispatches to CPU or DMA handlers. Each handler copies data, advances positions, either completes the transfer or starts the next chunk, and resets hardware on error.

## Dependencies
The driver uses SPI core, platform/OF APIs, GPIO descriptors, clocks, resets, DMAengine, coherent DMA memory, completions, spinlocks, runtime PM, system sleep PM, and IRQ threading.

## Integration Points
OF compatibles are `nvidia,tegra114-spi`, `nvidia,tegra124-spi`, and `nvidia,tegra210-spi`. SPI clients can provide `nvidia,tx-clk-tap-delay` and `nvidia,rx-clk-tap-delay`. The host supports CPOL, CPHA, CS_HIGH, LSB_FIRST, dual TX/RX, 3-wire, 4-32 BPW, four chip selects, GPIO CS descriptors, and hardware CS timing.

## Risks
This snapshot contains apparent syntax anomalies including an extra `{` near `tegra_spi_calculate_curr_xfer_param()` and an extra closing brace after `tegra_spi_isr()`, which are build-risk signals. DMA buffer packing/unpacking is sensitive to word size and tail lengths; regressions can corrupt non-8-bit transfers. Timeout handling resets the controller and invalidates `last_used_cs`, but a late IRQ can still race with completion state. Hardware CS is used only for a narrow single-transfer case; multi-transfer CS behavior depends on cached `cs_control` and GPIO/software CS state. DMA channels are required for the normal large-transfer path, and probe fails if unavailable.

## Test/Build Signals
Build signals should include all three compatibles and `set_cs_timing` support. Runtime tests should cover PIO below FIFO depth, DMA above FIFO depth, RX-only/TX-only/full-duplex, non-8-bit BPW, LSB-first, 3-wire, dual-bit transfers, GPIO CS versus hardware CS, tap delay changes by chip select, timeout/error reset, runtime suspend/resume, and system suspend/resume register restore.
