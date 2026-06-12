# Research: sources/linux/include/net/libeth/rx.h

## Purpose
This header defines libeth receive-side buffer management and descriptor metadata helpers. It covers page-pool fill queues, Rx buffer sizing/headroom, DMA synchronization, abstract packet-type decoding, checksum/hash metadata, and receive queue element information.

## Important APIs and Data Structures
Headroom and sizing macros include `LIBETH_SKB_HEADROOM`, `LIBETH_XDP_HEADROOM`, `LIBETH_MAX_HEADROOM`, `LIBETH_RX_LL_LEN`, `LIBETH_MAX_HEAD`, `LIBETH_RX_PAGE_ORDER`, `LIBETH_RX_BUF_STRIDE`, and `LIBETH_RX_PAGE_LEN()`. `struct libeth_fqe` stores a page-pool `netmem_ref`, offset, and truesize. `enum libeth_fqe_type` distinguishes MTU, short, and header buffers. `struct libeth_fq` stores hot fill-queue page-pool state plus cold queue configuration.

`struct libeth_rx_pt` describes decoded packet type: outer IP, fragmentation, tunnel type/end protocol, inner protocol, payload hash layer, and XDP RSS hash type. `struct libeth_rx_csum` carries decoded checksum offload status and raw checksum. `struct libeth_rqe_info` stores descriptor packet length, packet type, end-of-packet, MAC error, and VLAN tag. APIs include `libeth_rx_fq_create()`, `libeth_rx_fq_destroy()`, `libeth_rx_alloc()`, `libeth_rx_recycle_slow()`, `libeth_rx_sync_for_cpu()`, `libeth_rx_pt_gen_hash_type()`, and hash/checksum capability helpers.

## Control Flow
Drivers create a fill queue, then call `libeth_rx_alloc()` per descriptor to allocate page-pool-backed netmem and program the returned DMA address. After hardware writes a packet, `libeth_rx_sync_for_cpu()` either recycles empty buffers or syncs DMA for CPU access. Descriptor packet-type fields are decoded into `libeth_rx_pt`, which is then used to decide whether checksum and hash metadata are valid and to set skb hash state.

## Dependencies
The header depends on VLAN/Ethernet constants, page-pool netmem helpers, XDP definitions, skb/netdevice features, DMA mapping values, packet hash types, and optional IPv6 support. It also relies on NAPI context for fill-queue creation.

## Integration Points
libeth-capable Ethernet drivers use this for common Rx queue allocation, XDP-compatible headroom, page-pool recycling, descriptor metadata decoding, skb hash/checksum setup, and statistics around header split or fragments.

## Risks
Buffer length and truesize calculations must match device DMA limits and page-pool configuration. Zero-length DMA completions recycle the buffer immediately; drivers must not touch it afterward. IPv6 packet-type reporting is compiled down when IPv6 is disabled. Checksum/hash helpers already test netdev feature flags, so duplicating or bypassing those tests can set invalid skb metadata.

## Test and Build Signals
Signals include Rx queue create/destroy, page-pool allocation failure handling, DMA sync on nonzero packet lengths, recycling empty fragments, XDP headroom correctness, checksum/hash feature toggles, IPv4/IPv6 packet-type decoding, VLAN metadata, and descriptor MAC error handling.
