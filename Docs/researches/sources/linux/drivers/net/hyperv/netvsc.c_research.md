# Research: sources/linux/drivers/net/hyperv/netvsc.c

## Purpose
`netvsc.c` implements the Hyper-V synthetic network device core that talks to the host NetVSP over VMBus. It negotiates NVSP protocol version, allocates shared send/receive GPADL buffers, opens and tears down VMBus channels, sends RNDIS packets, processes host completions and receive packets under NAPI, manages multi-send batching and receive completions, and switches datapath state between the synthetic NIC and an associated VF.

## Important APIs/data structures
- `netvsc_device_add()` creates and initializes `struct netvsc_device`, channel state, XDP rxq metadata, NAPI, VMBus channel callbacks, NVSP negotiation, and GPADL buffers.
- `netvsc_device_remove()` revokes buffers, closes channels, disables NAPI, clears the RCU `nvdev` pointer, tears down GPADLs, and schedules RCU free.
- `netvsc_connect_vsp()`, `negotiate_nvsp_ver()`, and `netvsc_init_buf()` implement host protocol negotiation and shared buffer setup.
- `netvsc_send()` is the main transmit entry for RNDIS packets and XDP TX; `netvsc_send_pkt()` sends the actual NVSP message over VMBus.
- `netvsc_send_completion()` and `netvsc_send_tx_complete()` process transmit completions and release send-buffer slots, DMA mappings, skb ownership, and stopped queues.
- `netvsc_receive()`, `netvsc_receive_inband()`, and `netvsc_process_raw_pkt()` dispatch receive descriptors and in-band control messages.
- `netvsc_poll()` and `netvsc_channel_cb()` implement NAPI scheduling and ring draining.
- `netvsc_switch_datapath()` sends NVSP v4 datapath switching requests for synthetic versus VF path.

## Control flow
Device add initializes every channel entry with the primary VMBus channel, stats, and XDP rxq info, enables NAPI on queue 0, opens the VMBus channel, negotiates the highest supported NVSP version, sends the NDIS version/config, establishes a receive GPADL, sends it to the host, parses receive section details, allocates per-channel copy buffers and completion rings, establishes a send GPADL, and publishes `nvdev` through RCU only after the channel table is ready.

Transmit enters through `netvsc_send()`. Control packets and XDP packets go directly to `netvsc_send_pkt()`. Normal skb data may be batched in a pre-registered send-buffer section via per-channel `multi_send_data`; small bursts are copied together, partial-copy mode copies only the RNDIS header when data does not fit, and pending batched packets are flushed before the current packet when needed. `netvsc_send_pkt()` builds an NVSP RNDIS send message, optionally maps page buffers for isolation VMs, builds a multi-page-buffer descriptor, sends over the selected VMBus channel, and stops or wakes the netdev queue based on ring capacity and outstanding sends.

Receive work starts from the VMBus channel callback, which disables host interrupts and schedules NAPI. `netvsc_poll()` iterates VMBus packet descriptors until budget or ring exhaustion, dispatches completions, transfer-page receive packets, and in-band control messages, flushes XDP redirects if requested, sends queued receive completions back to the host, and re-enables interrupts when NAPI completes. Transfer-page receive validates message sizes, page-set id, range count, offsets, and buffer sizes before passing each RNDIS payload to `rndis_filter_receive()`. Removal reverses setup and waits for safe RCU/freeing boundaries.

## Dependencies
The file depends on Hyper-V VMBus channel APIs, GPADL establishment/teardown, NAPI/netdevice queue APIs, RNDIS filter callbacks, trace hooks from `netvsc_trace.h`, DMA mapping for isolation VMs, XDP rxq registration, RCU, completion/waitqueue primitives, bitmap send-section allocation, and the protocol definitions in `hyperv_net.h`.

## Integration points
The front-end driver calls `netvsc_device_add()`, `netvsc_device_remove()`, `netvsc_send()`, `netvsc_poll()`, and `netvsc_switch_datapath()` through prototypes in `hyperv_net.h`. RNDIS filtering is invoked on receive and during setup. `netvsc_bpf.c` shares channel XDP state and uses `netvsc_send()` indirectly for XDP TX. VMBus invokes `netvsc_channel_cb()` for inbound ring activity. Host in-band messages update RSS send tables and VF association state used by the wider driver.

## Risks
The most sensitive areas are host-provided length validation, GPADL lifetime, RCU publication/removal of `nvdev`, NAPI disable ordering, and send-buffer bitmap ownership. Isolation VM DMA mapping rewrites page buffer PFNs and must always unmap on completion or send failure. Multi-send batching changes skb ownership, packet lengths, and send-section lifetime; errors can leak slots or free the wrong skb. Receive completion rings can fill under load and must be drained without losing host acknowledgments. Protocol negotiation must reject insufficient NVSP versions when isolation is required.

## Test/build signals
Build coverage requires the full Hyper-V netvsc object set. Runtime signals include successful VMBus open, NVSP version negotiation, NDIS config send, receive/send GPADL setup and teardown, normal TX completions, queue stop/wake behavior under ring pressure, RX transfer-page validation, RNDIS receive delivery, NAPI rescheduling, RSS table updates, VF association and datapath switch requests, isolation-VM DMA map/unmap behavior, and clean removal while traffic is active.
