# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_trace.h

## Purpose

`hns3_trace.h` defines Linux tracepoints for HNS3 SKB and descriptor debugging. It provides reusable SKB event formatting for TX descriptor pressure, GRO, and TSO, plus descriptor dump events for TX and RX rings. `hns3_enet.c` includes it with `CREATE_TRACE_POINTS` so the tracepoints are instantiated once.

## Important APIs/data structures

- `TRACE_SYSTEM hns3` names the tracepoint subsystem.
- `DESC_NR` computes how many `u32` words make up `struct hns3_desc`, allowing descriptor contents to be copied and printed as an array.
- `DECLARE_EVENT_CLASS(hns3_skb_template, ...)` records SKB head length, total length, fragment count, checksum state, TCP header length, GSO size/count/type, frag_list presence, and fragment sizes.
- `DEFINE_EVENT(hns3_skb_template, hns3_over_max_bd, ...)` logs SKBs that exceed descriptor-layout expectations.
- `DEFINE_EVENT(hns3_skb_template, hns3_gro, ...)` logs hardware GRO completion metadata after the driver prepares the SKB.
- `DEFINE_EVENT(hns3_skb_template, hns3_tso, ...)` logs TSO SKBs after TSO descriptor metadata is built.
- `TRACE_EVENT(hns3_tx_desc, ...)` records ring index, next-to-use, next-to-clean, descriptor DMA base, netdev name, and a copy of the current TX descriptor.
- `TRACE_EVENT(hns3_rx_desc, ...)` records ring index, next-to-use, next-to-clean, descriptor DMA base, current RX buffer DMA address, netdev name, and a copy of the current RX descriptor.

## Control flow

This header defines trace event schemas. The runtime call sites are in `hns3_enet.c`: TX descriptor filling invokes `trace_hns3_tx_desc()`, RX descriptor consumption invokes `trace_hns3_rx_desc()`, TSO setup invokes `trace_hns3_tso()`, hardware GRO completion invokes `trace_hns3_gro()`, and over-limit SKB handling invokes `trace_hns3_over_max_bd()`.

Each tracepoint copies data into per-event trace storage in `TP_fast_assign()`, then formats it with `TP_printk()`. The descriptor events copy the full hardware descriptor into a fixed-size u32 array so tracing does not depend on the descriptor memory remaining valid after the event.

## Dependencies

- Linux tracepoint infrastructure from `<linux/tracepoint.h>` and `<trace/define_trace.h>`.
- `struct sk_buff`, SKB helper APIs, `struct skb_shared_info`, and fragment helpers from the networking stack.
- HNS3 types and helpers from `hns3_enet.h`, especially `struct hns3_desc`, `struct hns3_enet_ring`, and `hns3_shinfo_pack()`.
- Ring fields rely on the HNAE3 queue/handle/netdev relationships reachable as `ring->tqp->handle->kinfo.netdev`.

## Integration points

- Included by `hns3_enet.c` after defining `CREATE_TRACE_POINTS`; other files can include the generated trace declarations without instantiating them.
- Trace events expose internal TX/RX descriptor state to ftrace/perf/tracefs users for debugging descriptor formatting, ring pointer movement, TSO/GRO behavior, and SKB fragmentation issues.
- `hns3_shinfo_pack()` in `hns3_enet.c` is a support routine specifically used to make SKB fragment sizes printable by the SKB template.

## Risks

- Tracepoint definitions reference driver structures directly. Field renames or layout changes in `hns3_enet.h` or HNAE3 queue structures require synchronized tracepoint updates.
- `DESC_NR` assumes `struct hns3_desc` is cleanly representable as u32 words; changing descriptor size or packing could alter trace output.
- Trace events read ring and SKB fields at call sites in hot TX/RX paths. Although tracepoints are normally low overhead when disabled, added work in `TP_fast_assign()` matters when enabled under traffic.
- `hns3_skb_template` computes header lengths using TCP helpers based on encapsulation state. Malformed SKBs in error paths could make trace output misleading if headers are not set as expected.

## Test/build signals

- Build validation requires tracepoint generation to succeed with `CREATE_TRACE_POINTS` in exactly one translation unit.
- Runtime validation can enable `hns3:*` events in tracefs and send traffic that exercises TSO, GRO, high-fragment SKBs, TX descriptor fill, and RX descriptor receive paths.
- Useful debugging signals include descriptor word dumps matching hardware expectations, ring NTU/NTC movement, SKB GSO metadata, and fragment-size arrays during linearization or descriptor-limit investigations.
