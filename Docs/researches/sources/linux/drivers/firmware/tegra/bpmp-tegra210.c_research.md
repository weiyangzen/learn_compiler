# Research: sources/linux/drivers/firmware/tegra/bpmp-tegra210.c

## Purpose
This file implements the BPMP transport operations for Tegra210. Unlike the Tegra186 path, it uses atomics/register windows and an arbitration semaphore to exchange messages with BPMP, plus LIC interrupt retriggering as the doorbell.

## Important APIs and Data Structures
`struct tegra210_bpmp` holds mapped atomics registers, arbitration semaphore registers, and TX IRQ data used for doorbell retriggering. The exported operation table is `tegra210_bpmp_ops`. Channel state constants (`SL_SIGL`, `SL_QUED`, `MA_FREE`, `MA_ACKD`) encode ownership/status bits in the semaphore register. `tegra210_bpmp_channel_init()` maps a channel mailbox window returned by BPMP atomics.

## Control Flow
Initialization maps two platform resources, initializes the CPU TX/RX and threaded channels, fetches TX/RX IRQs, stores TX IRQ data for retrigger, and requests the RX IRQ. Channel readiness checks compare semaphore status against expected channel states. Posting requests clears the channel mask, posting responses sets `MA_ACKD`, and acknowledgement transitions clear or set the required semaphore bits. The RX interrupt handler calls `tegra_bpmp_handle_rx()`.

## Dependencies
The file depends on MMIO accessors, platform resources, named IRQs `"tx"` and `"rx"`, LIC interrupt retrigger support, iosys map helpers, and the generic BPMP core/ops contract.

## Integration Points
The BPMP core selects `tegra210_bpmp_ops` for the `nvidia,tegra210-bpmp` compatible. The common transfer functions operate on the channel iosys maps initialized here while all notification and channel state transitions are backed by Tegra210-specific hardware registers.

## Risks
Doorbell signaling fails if the TX IRQ chip lacks `irq_retrigger`. Channel base addresses are fetched from BPMP through atomics and then ioremapped with a fixed 0x80 size, so bad firmware/register data can break all messaging. The semaphore state machine must match BPMP firmware exactly; incorrect bit transitions can make channels appear permanently busy or lose responses.

## Test and Build Signals
Build requires Tegra210 SoC support and BPMP core compilation. Runtime validation should confirm resource mapping, named IRQ discovery, RX IRQ delivery, successful BPMP ping, working threaded transfer, and correct behavior when channels transition through request, response, and acknowledgement states.
