# Research: sources/linux/include/net/mana/mana.h

## Purpose
This header defines the Microsoft Azure Network Adapter ethernet driver interface above GDMA. It covers RX/TX queue state, completion formats, RSS, XDP, ethtool/debugfs stats, vPort objects, firmware command messages, and exported driver entry points.

## Important APIs and Data Structures
Key runtime structures are `mana_context` for adapter-wide state, `mana_port_context` for each netdev/vPort, `mana_txq`, `mana_rxq`, `mana_cq`, and `mana_tx_qp` for queue pairs, and `mana_recv_buf_oob`/`mana_tx_package` for posted RX/TX work. Hardware data includes TX short/long OOB formats, RX/TX completion OOBs, command request/response structs for device/vPort config, WQ object lifecycle, RX steering, filters, link, bandwidth clamp, GF stats, and PHY stats. APIs include `mana_start_xmit()`, `mana_attach()`, `mana_detach()`, `mana_probe()`, `mana_remove()`, XDP hooks, RSS configuration, vPort config, WQ object creation/destruction, stats queries, and `mana_get_primary_netdev()`.

## Control Flow
Probe creates the adapter context from a GDMA device, queries device and vPort configuration, creates ports, and attaches queues. TX builds OOB metadata and SGLs, posts GDMA WQEs, tracks pending SKBs, and handles TX CQEs in NAPI. RX preallocates buffers, posts receive WQEs, interprets RX completion OOBs, runs optional XDP, updates stats, and recycles buffers/page-pool state. Control flow for RSS, filters, bandwidth, link, and stats sends HWC commands using the GDMA request header format.

## Dependencies
The header depends on `gdma.h`, `hw_channel.h`, XDP/page_pool/BPF types, netdevice, ethtool, debugfs, workqueues, net shaper handles, DMA mapping, and hardware protocol constants shared with firmware.

## Integration Points
It integrates MANA ethernet with the Linux netdev TX/RX model, NAPI, XDP, ethtool stats, debugfs, net shaper configuration, RDMA companion probing, and GDMA/HWC firmware control. `mana_port_context` is the bridge between netdev operations and GDMA queue objects.

## Risks
Queue sizes, SGE limits, CQE coalescing, XDP MTU limits, and hardware OOB bitfields are easy to break. Firmware command structs are ABI-sensitive. Stats counters use synchronization and must remain aligned with `MANA_STATS_*_COUNT`. Detach/suspend paths must handle in-flight queues, BPF programs, and preallocated RX buffers carefully.

## Test and Build Signals
Build signals include MANA ethernet, XDP, ethtool, and net shaper enabled builds. Runtime signals include probe/attach success, working TX/RX queues, RSS table programming, XDP transmit/redirect/drop behavior, ethtool/debugfs stats, link and bandwidth command responses, and clean detach/remove.
