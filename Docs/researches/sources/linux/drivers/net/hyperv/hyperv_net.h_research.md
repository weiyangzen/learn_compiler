# Research: sources/linux/drivers/net/hyperv/hyperv_net.h

## Purpose
`hyperv_net.h` is the shared contract header for the Hyper-V netvsc driver. It defines NVSP, RNDIS, NDIS offload/RSS, buffer, channel, stats, XDP, and netdevice context structures used by `netvsc.c`, the RNDIS filter, the front-end driver, and BPF/XDP support.

## Important APIs/data structures
- `struct hv_netvsc_packet` is the compact per-skb transmit descriptor stored in `skb->cb`; it tracks RNDIS header size, page-buffer count, queue index, batching totals, send-buffer index, and optional DMA ranges.
- `struct netvsc_device_info` carries creation-time sizing, channel count, MAC address, RSS key, and optional BPF program.
- `struct rndis_device` tracks RNDIS state, request IDs, request list, multicast work, filter flags, link state, hardware MAC, and RSS key.
- NVSP protocol constants, message types, status codes, and packed message structs describe the host/guest wire protocol from versions 1 through 6.1.
- Buffer constants define MTU limits, receive/send buffer defaults and maxima, section sizes, channel counts, batching limits, XDP headroom, and VMBus packet sizing.
- `struct net_device_context` is the netdev private state: Hyper-V device pointer, RCU `netvsc_device`, reconfiguration work, stats/debug settings, RSS indirection tables, VF association state, datapath selection, and hibernation-saved config.
- `struct netvsc_channel` is per-channel state: VMBus channel, NAPI instance, multi-send batching state, receive completion ring, RSC aggregation state, XDP program/rxq info, and per-channel stats.
- `struct netvsc_device` is the active synthetic NIC state: NVSP version, destroy/tx-disable flags, GPADL-backed receive/send buffers, completion objects, channel limits, RNDIS extension, batching parameters, and channel table.
- RNDIS/NDIS definitions include request/response formats, packet info, checksum/LSO/RSC/offload structures, RSS parameters, VLAN info, and packet type flags.
- Function prototypes expose netvsc core lifecycle, send/receive, NAPI callbacks, XDP/BPF operations, RNDIS filter operations, MAC setting, datapath switching, and DMA unmap.

## Control flow
The header does not execute code, but it determines the state transitions used by the implementation. Device add allocates `struct netvsc_device`, fills channel entries, negotiates NVSP messages, establishes GPADL buffers, and exposes the device through the RCU pointer in `struct net_device_context`. Transmit constructs `struct hv_netvsc_packet` descriptors and sends NVSP RNDIS packets over the chosen channel. Receive paths fill `struct nvsc_rsc`, call RNDIS filtering, run optional XDP programs, account stats, and enqueue receive completions. VF association messages update `net_device_context` and datapath switching uses NVSP v4 messages.

## Dependencies
This header depends on Linux list, Hyper-V VMBus, RNDIS, jhash, and XDP headers. Its protocol structs must match Hyper-V NetVSP expectations exactly, so many protocol messages are packed. It also assumes netdevice, skb, NAPI, BPF, DMA, RCU, and per-CPU stats types are available through includers.

## Integration points
`netvsc.c` consumes the NVSP, buffer, channel, and packet descriptors. `netvsc_bpf.c` uses XDP-related prototypes, `netvsc_channel`, stats, and `net_device_context`. The RNDIS filter uses RNDIS/NDIS structures, OIDs, and offload/RSS constants. The front-end driver uses `net_device_context`, VF state, feature flags, and exported prototypes. Kbuild compiles all of those files into the same `hv_netvsc` object.

## Risks
Packed protocol structure layout is ABI-sensitive; accidental field reordering or padding changes can break host communication. The header is a dense shared state surface, so changes to queue counts, buffer sizes, or feature flags can affect multiple translation units. RCU pointers (`nvdev`, `vf_netdev`, channel BPF programs) require callers to use the right lock/read-side primitive. `skb->cb` storage for `hv_netvsc_packet` depends on the descriptor remaining small. XDP limits depend on `NETVSC_XDP_HDRM` and page-sized buffer assumptions.

## Test/build signals
Compile signals come from all Hyper-V netvsc objects including this header without layout or type mismatches. Runtime signals include successful NVSP negotiation, RNDIS initialization, send/receive GPADL setup, multi-channel RSS operation, VF association/datapath switching, checksum/LSO/RSC offload configuration, XDP attach/run/xmit behavior, and clean device removal with RCU-delayed free.
