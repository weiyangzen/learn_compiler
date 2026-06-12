# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwsignal.c

## Purpose

`fwsignal.c` implements brcmfmac firmware signalling over TLV headers carried in data packets above the BDC protocol. It handles firmware-driven flow control, per-peer/per-interface packet queues, host-to-device packet tags, firmware TX status, requested-packet credit handling, bus flow blocking, TIM update signalling, and host-side AMPDU RX reordering.

The file is the main queueing and credit engine for transports that use firmware signalling. It can also operate in an "avoid queueing" mode when firmware flow control is disabled and the bus does not force FWS queues.

## Important APIs/Data Structures

- Public entry points exported through `fwsignal.h`: `brcmf_fws_attach`, `brcmf_fws_detach`, `brcmf_fws_debugfs_create`, `brcmf_fws_queue_skbs`, `brcmf_fws_fc_active`, `brcmf_fws_hdrpull`, `brcmf_fws_process_skb`, interface reset/add/delete helpers, bus TX completion, bus-block notification, and RX reorder handling.
- TLV definitions are generated from `BRCMF_FWS_TLV_DEFLIST`, covering MAC open/close, interface open/close, credit requests, TX status, packet tags, FIFO credit return, pending traffic bitmap, host reorder, and filler bytes.
- `struct brcmf_skbuff_cb` overlays `skb->cb` with bus flags, interface flags, HTOD tag, sequence data, queue state, and MAC descriptor pointer.
- `struct brcmf_fws_info` holds driver state, spinlock, statistics, hanger table, FIFO credits, per-FIFO enqueue counts, workqueue, MAC descriptor table, credit maps, flow-block state, and mode flags.
- `struct brcmf_fws_mac_descriptor` models per-interface/per-peer queue state, request credits, packet queues, suppression state, access-category bitmap, and sequence counters.
- The hanger (`struct brcmf_fws_hanger`) maps firmware-visible host slots to in-flight SKBs.

## Control Flow

Attach allocates `brcmf_fws_info`, creates a single-thread workqueue when needed, registers firmware event handlers for FIFO credit maps and BCMC credit support, enables TLV signalling via the `"tlv"` iovar, tries to enable `ampdu_hostreorder`, detects reusable sequence support through `"wlfc_mode"`, initializes the hanger and default MAC descriptor, and returns the FWS context.

Transmit flow starts in `brcmf_fws_process_skb`. The function derives FIFO from multicast state and packet priority, finds a destination MAC descriptor, reserves a hanger slot and HTOD tag, queues the packet into the descriptor PSQ, and schedules the dequeue worker. The worker drains queues by FIFO priority, honors bus blocking, checks whether firmware credit control is active, consumes or borrows FIFO credits, pushes TLV headers with `brcmf_fws_hdrpush`, and calls `brcmf_proto_txdata`. Failed protocol sends roll back the packet to the queue and return credits.

Receive-side signalling enters through `brcmf_fws_hdrpull`. It walks the TLV stream, validates known fixed lengths, dispatches each signal to handlers such as MAC descriptor updates, interface state updates, credit-map notifications, TX status processing, request handling, FIFO credit return, and host RX reorder data capture, then removes the signal header from the SKB.

TX completion flow uses firmware TX status TLVs or bus completion failures to pop or suppress hanger entries, finalize SKBs, return credits, and reschedule queue draining. RX reorder flow stores out-of-order packets in per-flow reorder slots and emits in-order SKB lists to `brcmf_netif_rx`.

## Dependencies

This file depends on Linux SKB, netdevice, spinlock, workqueue, Ethernet helpers, jiffies, and cfg80211 headers. Internal dependencies include `core.h`, `debug.h`, `bus.h`, `fwil.h`, `fwil_types.h`, `fweh.h`, `p2p.h`, `cfg80211.h`, `proto.h`, `bcdc.h`, and `common.h`. It uses `brcmu_pktq` queue helpers, firmware iovar helpers, firmware event registration, protocol TX/header helpers, bus TX queues, and cfg80211/P2P management paths.

## Integration Points

The protocol layer calls `brcmf_fws_process_skb` before data transmit and `brcmf_fws_hdrpull` after receiving packets with signal headers. Interface lifecycle code calls add/reset/delete helpers so each `brcmf_if` owns a matching firmware-signalling descriptor. The bus layer reports flow blocking and TX completion through `brcmf_fws_bus_blocked` and `brcmf_fws_bustxcomplete`. Firmware event handling supplies credit maps and BCMC credit support. Debugfs exposes FWS counters through `fws_stats` when debug support is compiled in.

## Risks

The highest risks are queue/credit imbalance and hanger-slot lifetime errors, because missed returns can stall traffic and double frees can corrupt SKBs. `skb->cb` ownership must remain compatible with protocol and bus layers. TLV parsing is firmware-facing, so malformed lengths or unexpected signal order can desynchronize packet data. RX reorder logic has wraparound and pending-slot edge cases. Locking is also delicate: the FWS spinlock is dropped around protocol transmit and reacquired for rollback, so descriptor lifetime and bus-block changes must remain consistent.

## Test/Build Signals

Build signals include successful compilation with `DEBUG` both enabled and disabled, because the stats reader and TLV naming paths differ. Runtime signals include successful attach with `"tlv"` enabled, FIFO credit-map events received, no growth in debugfs error counters, stable traffic under AP/STA/P2P modes, recovery from bus flow block/unblock, and correct AMPDU delivery under reorder stress. Regression tests should cover credit exhaustion, borrowed credits, firmware-suppressed packets, interface teardown with queued traffic, and signal-only packets.
