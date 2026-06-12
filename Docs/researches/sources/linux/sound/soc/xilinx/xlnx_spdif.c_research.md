# Research: sources/linux/sound/soc/xilinx/xlnx_spdif.c

## Purpose

`xlnx_spdif.c` implements the ASoC DAI driver for Xilinx S/PDIF soft IP. It supports either transmit or receive mode, configures the S/PDIF clock divider from a device-tree audio clock value, handles receive channel-status IRQs, and gates stream start on detected incoming audio for capture.

## Important APIs/Data Structures

- `struct spdif_dev_data` stores mode, audio clock rate, receive channel-status flag, MMIO base, AXI clock, and wait queue.
- `xlnx_spdif_tx_dai` and `xlnx_spdif_rx_dai` expose playback or capture DAIs with 2 channels, S16_LE/S24_LE, and 32-192 kHz family rates.
- `xlnx_spdif_dai_ops` provides startup, shutdown, trigger, and hw_params.
- Register masks control core enable, FIFO flush, channel-status IRQ, global IRQ enable, clock configuration bits, and soft reset.

## Control Flow

Probe enables the AXI clock, maps MMIO, reads `xlnx,spdif-mode`, and chooses TX when mode is nonzero or RX when zero. RX mode requests the platform IRQ and initializes a wait queue. Probe then reads `xlnx,aud_clk_i`, registers the selected DAI, and soft-resets the core.

Startup flushes the FIFO and, for capture, enables channel-status and global IRQs. RX IRQ acknowledges a channel-status update, disables further channel-status IRQs, marks `rx_chsts_updated`, and wakes waiters. `hw_params()` computes the clock divisor from `aclk / (2 * 32 * sample_rate)` and maps allowed divisors to hardware clock config values. Trigger enables the core on start and waits up to 40 ms for RX stream detection on capture; stop clears core enable. Shutdown soft-resets the core.

## Dependencies

The driver depends on clock, MMIO, platform IRQ/resource, OF property APIs, ALSA SoC DAI APIs, PCM params, and Linux wait queues.

## Integration Points

Device-tree compatible is `xlnx,spdif-2.0`. Required properties are `xlnx,spdif-mode` and `xlnx,aud_clk_i`; RX mode also requires an IRQ. The DAI pairs with a PCM platform such as the Xilinx audio formatter in a card-level topology.

## Risks

The `xlnx,aud_clk_i` property is a static integer rather than a managed clock rate, so device tree must match hardware. Capture start can fail if channel status is not reported within 40 ms even when audio arrives later. Startup enables RX IRQs but the IRQ handler disables channel-status IRQ after one update; repeated starts rely on startup re-enabling it. Only specific divisors are accepted.

## Test/Build Signals

Runtime validation includes successful TX/RX DAI selection by `xlnx,spdif-mode`, valid clock divisor programming for each advertised sample rate, RX IRQ wakeup before trigger timeout, FIFO flush on startup, soft reset on shutdown/probe, and S16_LE/S24_LE two-channel playback/capture through the linked PCM component.
