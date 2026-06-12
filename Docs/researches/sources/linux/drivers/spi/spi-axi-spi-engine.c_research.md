# Research: sources/linux/drivers/spi/spi-axi-spi-engine.c

## Purpose
`spi-axi-spi-engine.c` drives the Analog Devices AXI SPI Engine IP. Instead of directly toggling registers per transfer, it compiles SPI messages into a small instruction program, feeds command/TX FIFOs, drains RX FIFOs by interrupt, and optionally supports SPI offload trigger programs.

## Important APIs and Data Structures
- `struct spi_engine_program` is a flexible array of 16-bit SPI Engine instructions.
- `struct spi_engine_message_state` tracks remaining command instructions and TX/RX buffer positions for the current message.
- `struct spi_engine_offload` stores offload assignment/preparation flags, offload number, cached SPI mode, lane masks, optimized BPW, and multi-lane mode.
- `struct spi_engine` stores clocks, lock, MMIO base, current message state, completion, interrupt mask shadow, CS inversion shadow, offload memory sizes, and offload capabilities.
- Controller callbacks include `optimize_message`, `unoptimize_message`, `transfer_one_message`, `setup`, `get_offload`, and `put_offload`.

## Control Flow
Probe allocates the host, optionally allocates one offload provider when `trigger-sources` exists, enables AXI and SPI reference clocks, maps registers, validates the ADI core version, reads data-width/offload-memory information, resets interrupt state, requests the IRQ, fills controller capabilities based on IP version, and registers the controller.

Message optimization first validates transfer constraints, computes effective speeds, captures offload-wide BPW and lane optimizations when possible, dry-runs compilation to size the program, allocates the program, compiles it, appends a sync instruction when needed, and prepares offload memory if the message uses offload. Compilation emits instructions for config, CS assert/deassert, lane masks, clock divider, bits-per-word, transfer chunks up to 256 words, sleeps, and state restoration.

Normal message transfer initializes current state, preloads command and TX FIFOs under lock, enables FIFO and sync interrupts, then waits up to five seconds for a sync completion. The IRQ handler acknowledges sync, refills command/TX FIFOs, drains RX FIFO, disables no-longer-needed interrupt sources, and completes the message when the expected sync ID arrives. Offload preparation writes static TX data and command instructions to offload memories; trigger enable writes common runtime config and enables the offload control bit, while trigger disable clears it and restores lane mode.

## Dependencies
- SPI core, SPI offload provider API, DMAengine for offload stream channel requests, ADI AXI version helpers, clocks, IRQs, completions, spinlocks, MMIO, iopoll, overflow/flex-array helpers, and SPI tracepoints.
- OF compatible `adi,axi-spi-engine-1.00.a`.
- Optional firmware/IP features are inferred from register version and device properties such as `trigger-sources` and `dma-names`.

## Integration Points
- Built through `CONFIG_SPI_AXI_SPI_ENGINE` as `spi-axi-spi-engine.o`.
- Host supports 1-32 bits per word, up to 8 chip-selects, CPOL/CPHA/3WIRE, optional CS_HIGH, optional MOSI idle controls, and optional multi-data-lane mode.
- Offload capability flags expose trigger support, RX/TX stream DMA, or static TX data depending on platform properties.
- `optimize_message` is required before transfer because `transfer_one_message` expects `msg->opt_state` to contain a compiled program.

## Risks
- Normal transfers time out after a fixed five seconds and then report likely broken hardware; recovery is limited to finalization and later reset action on device release.
- Offload only allows one assigned/prepared offload instance and rejects concurrent or mismatched reuse with bit flags.
- Offload messages cannot receive into normal RX buffers, and single-transfer offload through `transfer_one_message` is explicitly unsupported.
- Multi-lane support rejects unsupported modes and depends on valid lane maps supplied by the SPI core/platform.
- FIFO service relies on interrupts; if interrupt enable shadow and hardware state diverge, progress can stall.

## Test and Build Signals
- Build signal: `CONFIG_SPI_AXI_SPI_ENGINE` selects `spi-axi-spi-engine.o`.
- Probe requires IRQ, `s_axi_aclk`, `spi_clk`, MMIO, and a supported ADI AXI core version.
- Tests should cover message optimization/unoptimization, CS_HIGH setup on IP >= 1.2, MOSI idle mode on IP >= 1.3, multi-lane stripe/single transfers on IP >= 2.0, RX/TX FIFO refill/drain interrupts, timeout handling, offload static-TX preparation, offload RX/TX stream DMA channel requests, and version-gated behavior.
