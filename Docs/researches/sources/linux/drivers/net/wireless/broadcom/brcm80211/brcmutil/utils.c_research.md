# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmutil/utils.c

## Purpose
This file implements shared Broadcom utility functions for skb allocation/freeing, multi-precedence packet queues, board/dot revision string formatting, and debug packet hex dumps.

## Important APIs/Data Structures
Exported packet-buffer APIs are `brcmu_pkt_buf_get_skb` and `brcmu_pkt_buf_free_skb`. Packet queue APIs include enqueue/dequeue at tail/head, matched dequeue, tail dequeue, precedence flush, full queue flush, initialization, tail peek, multi-precedence length, and priority dequeue.

The queue code operates on `struct pktq` and `struct pktq_prec` from `brcmu_utils.h`, using per-precedence `sk_buff_head` queues, total length, max length, and `hi_prec` as a highest-nonempty hint. Formatting helpers are `brcmu_boardrev_str` and `brcmu_dotrev_str`; debug helpers are compiled under `DEBUG`.

## Control Flow
Allocation creates an skb of requested length, advances its tail with `skb_put`, and clears priority. Enqueue rejects full total or precedence queues, then queues at head or tail and updates total length and `hi_prec`. Dequeue functions remove an skb from a selected precedence, a matching skb, tail, or highest eligible precedence bitmap and decrement total length.

Initialization zeroes only the variable-sized prefix needed for the selected number of precedences, sets global and per-precedence maxima, and initializes skb queues. Flush walks queues safely, unlinks matching packets, frees them, and adjusts total length.

## Dependencies
The file depends on Linux netdevice, module, skb queue APIs, debug printing, and `brcmu_utils.h`. It exports symbols for use by other Broadcom wireless modules.

## Integration Points
Broadcom drivers use these helpers for TX/RX buffering, prioritized software queues, debug dumps, and human-readable chip/board revision reporting. The module metadata identifies this as the Broadcom 802.11n utility component.

## Risks
Queue operations do not take locks, so callers must provide serialization. `hi_prec` is updated on enqueue and lazily corrected in multi-dequeue, but simple per-precedence dequeues do not reduce it. The `dir` parameter in flush APIs is unused. `brcmu_pkt_buf_free_skb` warns if freeing a chained skb through this single-skb path.

## Test/Build Signals
Build with `CONFIG_BRCMUTIL` and with `DEBUG` enabled/disabled. Tests should cover full queue rejection, per-precedence limits, enqueue head/tail ordering, matched dequeue, multi-precedence priority dequeue, flush callbacks, `hi_prec` behavior after emptying high queues, skb allocation/freeing, and board/dot revision formatting.
