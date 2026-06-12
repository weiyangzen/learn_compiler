# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/msgbuf.c

## Purpose

`msgbuf.c` implements the brcmfmac message-buffer protocol used by DMA-capable bus transports such as PCIe. It translates driver protocol operations into host-to-device and device-to-host common-ring messages, manages DMA packet IDs, posts RX/control buffers, creates and deletes TX flowrings, processes firmware completions, and wires the implementation into `drvr->proto`.

## Important APIs/Data Structures

- Message layouts include `msgbuf_common_hdr`, ioctl request/response headers, TX post headers, RX buffer posts, event/control-buffer posts, completion headers, status messages, RX complete messages, and flowring create/delete/flush messages.
- `struct brcmf_msgbuf` is the protocol state: common rings, flowrings, DMA handles, RX buffer accounting, ioctl buffer state, flowring work items, waitqueue, packet ID maps, flow scheduler bitmaps, and workqueues.
- Packet ID tracking uses `struct brcmf_msgbuf_pktids` and `struct brcmf_msgbuf_pktid` to bind DMA addresses and SKBs to firmware request IDs.
- Protocol entry points installed at attach include query/set dcmd, TX queue, address-mode configuration, peer deletion, TDLS peer addition, RX reorder stub, header pull stub, and debugfs creation.
- External entry points are `brcmf_proto_msgbuf_attach`, `brcmf_proto_msgbuf_detach`, `brcmf_proto_msgbuf_rx_trigger`, and `brcmf_msgbuf_delete_flowring`.

## Control Flow

Attach allocates `brcmf_msgbuf`, creates the TX flow workqueue, allocates flow scheduling bitmaps, allocates a coherent ioctl buffer, installs protocol callbacks, maps bus-provided common rings and flowrings, initializes TX/RX packet ID arrays, attaches flowring state, fills RX data buffers, posts event and ioctl response buffers, and initializes flowring creation work.

DCMD flow sends `MSGBUF_TYPE_IOCTLPTR_REQ` on the control-submit ring, points firmware at the coherent ioctl buffer, waits up to `MSGBUF_IOCTL_RESP_TIMEOUT`, retrieves the response SKB by packet ID, copies returned data to the caller, and reports firmware status through `fwerr`.

TX data flow looks up or creates a flowring based on destination, priority, and interface. New flowrings are created asynchronously through work items that allocate coherent ring memory and submit `MSGBUF_TYPE_FLOW_RING_CREATE`. Open flowrings enqueue SKBs, schedule TX work, map packet data for DMA, reserve ring entries, emit `MSGBUF_TYPE_TX_POST`, and complete writes in batches.

RX/completion flow is triggered by `brcmf_proto_msgbuf_rx_trigger`, which drains RX, TX, and control completion rings. Message dispatch handles general/ring status, flowring create/delete completion, ioctl completion, firmware events, TX status, and RX completion. RX data buffers and control buffers are reposted as completions consume them.

Detach cancels work, drains pending flowring work items, frees bitmaps, destroys the TX workqueue, detaches flowring state, frees coherent ioctl memory, releases all outstanding packet IDs/SKBs, frees flowring DMA handles, and clears `drvr->proto->pd`.

## Dependencies

The file uses Linux networking, Ethernet helpers, DMA mapping/coherent allocation, workqueues, waitqueues, atomics, bit operations, and SKBs. Internal dependencies include `core.h`, `debug.h`, `proto.h`, `msgbuf.h`, `commonring.h`, `flowring.h`, `bus.h`, and `tracepoint.h`. It relies on bus-provided `struct brcmf_bus_msgbuf` ring arrays and common-ring operations.

## Integration Points

The bus interrupt or polling path calls `brcmf_proto_msgbuf_rx_trigger`. The core protocol table calls msgbuf query/set dcmd and data TX functions through `drvr->proto`. Flowring operations integrate with per-peer/priority TX queueing. RX event messages enter `brcmf_fweh_process_skb`; RX data enters `brcmf_netif_rx` or monitor RX; TX status calls `brcmf_txfinalize`. Debugfs can expose `msgbuf_stats`.

## Risks

DMA lifetime and packet-ID reuse are the main risks: every mapped SKB must be unmapped exactly once and firmware request IDs are offset for TX posts. Flowring creation/deletion is asynchronous, so queues, DMA ring memory, and firmware completion order must stay synchronized. Control commands share a single ioctl buffer and wait state, so concurrent dcmd users require higher-level serialization. RX buffer starvation can occur if repost counts fall behind completions. Several firmware-facing lengths and ring item sizes depend on protocol version assumptions.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_BRCMFMAC_PCIE`; without that config, the header supplies stubs. Runtime signals include successful msgbuf attach, RX buffer feed reaching `max_rxbufpost`, dcmd responses arriving before timeout, flowring create completions opening rings, TX status completions freeing SKBs, RX data delivery, and no DMA mapping warnings. Stress tests should include many peers/priorities, flowring deletion during traffic, RX buffer pressure, ioctl timeout handling, and monitor-frame RX.
