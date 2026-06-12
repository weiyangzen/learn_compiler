# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/flowring.c

## Purpose
Manages per-peer/per-priority flow rings used by msgbuf data path to queue SKBs and apply per-interface flow control.

## Important APIs/data structures
Public functions include lookup/create/delete/open, TID lookup, enqueue/dequeue/reinsert, queue length, interface-index lookup, attach/detach, address-mode configuration, peer deletion, and TDLS peer addition. Internal constants define high/low watermarks and hash formulas. Rings store SKB queues and status; hash entries map MAC/fifo/ifidx to flow ids.

## Control flow
Lookup/create maps priority to FIFO, chooses STA indirect or AP/direct hashing, normalizes multicast to all-FF MAC/fifo 0, and treats TDLS peers as direct. Create finds a free hash slot and ring id, allocates a ring in CLOSED state, and initializes the SKB queue. Enqueue blocks the interface when queue length exceeds high watermark; dequeue unblocks below low watermark. Delete clears hash state, unblocks, finalizes queued SKBs as failed, and frees the ring. Address-mode or peer changes delete affected open flowrings through msgbuf.

## Dependencies
Uses Linux SKB queues, spinlocks, netdevice/etherdevice helpers, `core.h`, `bus.h`, `proto.h`, `msgbuf.h`, and `common.h`.

## Integration points
Msgbuf/PCIe TX path uses flow rings to associate packets with firmware flow IDs and to delete firmware-side rings. Core queue control is invoked through `brcmf_txflowblock_if`.

## Risks
Hash table is fixed-size and open-addressed; full table returns invalid id. Blocking scans all rings for the same ifidx, so status consistency matters. Peer/address mode changes can drop queued traffic by deleting flowrings. Snapshot shows a duplicate `brcmf_get_ifp` line but behavior is clear.

## Test/build signals
Runtime validation is sustained TCP/UDP traffic, multicast handling, TDLS peer traffic, AP/STA address-mode transitions, and flow-control recovery after queue pressure.
