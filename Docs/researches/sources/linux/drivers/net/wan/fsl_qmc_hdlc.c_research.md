# Research: sources/linux/drivers/net/wan/fsl_qmc_hdlc.c

## Purpose
`fsl_qmc_hdlc.c` implements an HDLC network driver over a Freescale/NXP QMC channel. It registers a generic HDLC netdevice, maps HDLC attach/ioctl operations onto QMC channel parameters and timeslots, optionally coordinates with a framer provider for E1/T1 line state, and uses asynchronous QMC read/write submissions for packet I/O.

## Important APIs and Data Structures
`struct qmc_hdlc` holds the device, QMC channel, netdev, optional framer, carrier mutex, framer notifier block, CRC mode, TX spinlock, eight TX descriptors, four RX descriptors, TX output index, and 32-bit slot map. `struct qmc_hdlc_desc` stores a netdev pointer, skb, DMA address, and DMA size for one queued transfer.

Important callbacks include framer helpers (`qmc_hdlc_framer_*`), RX completion and queueing (`qmc_hcld_recv_complete`, `qmc_hdlc_recv_queue`), TX completion and queueing (`qmc_hdlc_xmit_complete`, `qmc_hdlc_xmit_queue`, `qmc_hdlc_xmit`), timeslot map conversion, WAN ioctl handling, open/close, attach, and platform probe/remove.

## Control Flow
Probe obtains a child QMC channel, verifies it is in `QMC_HDLC` mode, reads current timeslot masks into a compact `slot_map`, optionally gets a framer, initializes the framer, allocates an HDLC device, wires HDLC attach/xmit operations, and registers the netdevice.

Open powers on the framer and registers a notifier, opens generic HDLC, updates carrier state, configures QMC HDLC parameters including CRC width and maximum frame/buffer sizes, prequeues receive descriptors, starts the QMC channel, and starts the netdev queue. TX takes the next free descriptor under `tx_lock`, maps the skb for DMA, submits a QMC write, advances the ring, and stops the queue when the next descriptor is still busy. TX completion unmaps DMA, frees the skb, updates stats, releases the descriptor, and wakes the queue. RX completion unmaps DMA, accounts QMC HDLC errors or strips the CRC, pushes the skb through `hdlc_type_trans()` and `netif_rx()`, then requeues the descriptor.

## Dependencies
The driver depends on the QMC channel API from `<soc/fsl/qe/qmc.h>`, DMA mapping, generic HDLC, netdevice/skbuff APIs, Linux bitmap helpers, platform/OF matching, and optionally the generic framer API.

## Integration Points
It matches device tree compatible `fsl,qmc-hdlc`. QMC integration uses `devm_qmc_chan_get_bychild()`, `qmc_chan_get_info()`, `qmc_chan_get_ts_info()`, `qmc_chan_set_ts_info()`, `qmc_chan_set_param()`, `qmc_chan_read_submit()`, `qmc_chan_write_submit()`, start/stop/reset calls, and async completions. Framer integration uses optional `fsl,framer` lookup, config mapping between Linux WAN `te1_settings` and `struct framer_config`, power sequencing, and status notifiers.

## Risks
Descriptor ownership is split between QMC async callbacks and the netdev TX path, so the TX spinlock and skb-null convention are central. RX requeue failure leaves fewer active RX buffers and increments errors. Timeslot translation assumes RX and TX masks are identical and that the compact slot map fits in 32 bits. The framer carrier path serializes `framer_get_status()` with a mutex, but notifier ordering during close/remove must remain balanced.

The visible source includes duplicate local declarations in `qmc_hdlc_framer_init()` and `qmc_hdlc_ioctl()`, which would be compile blockers if this file is built as shown.

## Test and Build Signals
Build signals are `module_platform_driver(qmc_hdlc_driver)`, OF table entry `fsl,qmc-hdlc`, and successful resolution of QMC and framer symbols. Runtime signals include successful QMC mode validation, correct slot-map reporting through `IF_GET_IFACE`, E1/T1 ioctl rejection/acceptance paths, HDLC attach accepting only NRZ with CRC16 or CRC32 PR1 CCITT, queue stop/wake under TX saturation, RX CRC stripping, and carrier changes following framer status events.
