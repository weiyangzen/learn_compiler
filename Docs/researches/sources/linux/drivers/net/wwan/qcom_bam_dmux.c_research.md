# Research: sources/linux/drivers/net/wwan/qcom_bam_dmux.c

## Purpose
Implements the Qualcomm BAM-DMUX WWAN raw-IP network driver. It multiplexes up to eight logical data channels over BAM DMA pipes, performs a shared-memory power-control handshake with the remote modem side, dynamically registers netdevs for remote-opened channels, and frames TX/RX packets with a small BAM-DMUX header.

## Important APIs/Data Structures
Module entry is `module_platform_driver(bam_dmux_driver)`. `struct bam_dmux` holds device state, power-control IRQ/state, SMEM state handles, DMA channels, RX/TX SKB DMA pools, TX ring state, work items, remote channel bitmap, and netdev pointers. `struct bam_dmux_hdr` is the wire header. `struct bam_dmux_skb_dma` pairs SKBs with DMA addresses. `struct bam_dmux_netdev` stores channel context. Netdev ops are open, stop, and start_xmit.

## Control Flow
Probe acquires `pc` and `pc-ack` IRQs and SMEM states, initializes runtime PM and work items, and powers on if the remote side already voted. Runtime resume waits for previous ack, votes power on, waits for ack and `pc_state`, initializes RX DMA if needed, and lazily requests TX DMA. RX buffers are prequeued; completion validates header magic/channel, handles DATA/OPEN/CLOSE commands, delivers data to the proper netdev, and requeues the buffer. TX queues SKBs in a 32-entry software ring, prepends header/padding, runtime-resumes the device, maps and submits DMA, or defers submission to wakeup work if resume is pending.

## Dependencies
Depends on platform device matching (`qcom,bam-dmux`), DMAengine, Qualcomm SMEM state, runtime PM, netdevice APIs, IRQs, workqueues, wait queues, completions, and SKB DMA mapping.

## Integration Points
Integrates Qualcomm remote processor BAM-DMUX channels with Linux raw-IP WWAN netdevs. Remote OPEN commands create or attach `wwan%d` interfaces; local netdev open/stop sends OPEN/CLOSE commands back.

## Risks
Power sequencing is complex: failures in remote ack, RX initialization, or TX DMA allocation can leave votes needing cleanup. TX ring ownership is protected by `tx_lock`, but deferred TX relies on `tx_deferred_skb` bits matching stable ring slots. RX DATA for inactive channels is dropped without creating channels. Header fields are host-endian in code; interoperability assumes matching layout/endian. Removal waits for remote suspend but must still force DMA termination.

## Test/Build Signals
Requires platform DT match, DMA channels named `rx`/`tx`, and Qualcomm SMEM state providers. Tests should cover remote open/close, runtime suspend/resume timeout paths, RX invalid header/channel, TX queue-full stop/wake, deferred TX after resume, netdev unregister during active DMA, and QMAP/IPv4/IPv6 protocol classification.
