# Research: sources/linux/drivers/mailbox/mtk-gpueb-mailbox.c

## Purpose
`mtk-gpueb-mailbox.c` implements a MediaTek GPUEB mailbox controller, currently described for MT8196. It exposes variant-defined logical channels with fixed TX/RX offsets and sizes and uses a shared IRQ plus polled TX completion.

## Important APIs/data structures
`struct mtk_gpueb_mbox` stores the device, clock, data/control MMIO regions, mailbox controller, channel runtime array, IRQ, and variant descriptor. `struct mtk_gpueb_mbox_chan` holds per-channel runtime state, name, index, atomic RX status, and descriptor pointer. `struct mtk_gpueb_mbox_chan_desc` defines channel name, index, TX/RX offsets, and lengths. The channel ops are `send_data`, `startup`, `shutdown`, and `last_tx_done`.

## Control flow
Probe gets the shared IRQ, prepared clock, two MMIO resources, variant data, channel runtime storage, and framework channels. Each channel validates RX length, builds an IRQ name, attaches private data, and starts blocked. Startup enables the clock, clears any pending channel IRQ, requests the shared threaded IRQ, and clears block state. The hard IRQ checks `RX_STS` for the channel bit and atomically transitions to full+blocked to serialize delivery. The thread copies RX data from the channel's MMIO offset into a stack buffer, clears the IRQ bit, calls `mbox_chan_received_data()`, and resets RX status. TX rejects sending while RX status is nonzero, writes 32-bit values in order to the TX area, and sets the channel IRQ bit. `last_tx_done()` polls `TX_STS`.

## Dependencies
The driver depends on MediaTek GPUEB register layout, OF match data, clocks, shared threaded IRQs, atomic state, MMIO accessors, and the mailbox framework.

## Integration points
It registers one mailbox channel per variant descriptor and relies on the default index-based mailbox xlate. MT8196 defines twelve named channels such as `gpufreq`, `sleep`, and `fast-dvfs`.

## Risks
The stack RX buffer is capped at 32 bytes, so variant descriptors must stay within `GPUEB_MBOX_MAX_RX_SIZE`. TX length is iterated in four-byte steps, assuming aligned word-size payloads. Rejecting TX while RX status is set may serialize traffic more strongly than some clients expect.

## Test/build signals
Signals include successful MT8196 variant registration, RX-size validation, clock enable/disable around channel use, shared IRQ dispatch to each channel, polled TX completion, and no `-EBUSY` under expected traffic.
