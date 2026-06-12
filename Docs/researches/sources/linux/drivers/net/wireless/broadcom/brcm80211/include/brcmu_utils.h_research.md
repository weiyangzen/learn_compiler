# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/include/brcmu_utils.h

## Purpose
This header declares shared Broadcom utility APIs and inline helpers for spin waiting, bit operations, packet queues, skb allocation, bitfield manipulation, debug dumps, and revision string formatting.

## Important APIs/Data Structures
`struct pktq_prec` wraps one `sk_buff_head` with a maximum length. `struct pktq` tracks number of precedences, highest precedence hint, total max, total length, and an array of precedence queues.

Inline helpers query queue length/availability/full/empty state, peek head/tail, query total queue state, and set/get masked 16-bit and 32-bit bitfields. Declared functions include packet queue enqueue/dequeue/flush variants, skb allocation/freeing, multi-precedence operations, debug printing, and board/dot revision formatting.

## Control Flow
`SPINWAIT` loops in 10 us increments while an expression remains true and the budget remains. Queue inline helpers are simple state reads; mutations are implemented in `utils.c`. Mask helpers clear and replace shifted fields in-place or extract shifted values.

## Dependencies
It includes Linux `skbuff.h` and assumes kernel integer types and `udelay` availability in users of `SPINWAIT`. Debug helpers depend on the `DEBUG` build symbol; when disabled, `brcmu_prpkt` and `brcmu_dbg_hex_dump` become no-op paths.

## Integration Points
Broadcom drivers include this header for packet queues, bitmaps, bitfield manipulation, and formatting. `brcmutil/utils.c` supplies the exported implementations, while `brcmutil/d11.c` uses the bitfield helpers for chanspec encoding.

## Risks
Queue structures have a fixed maximum of 16 precedences and are not internally synchronized. Bit macros use unparenthesized `1 <<` expressions in places, so callers should avoid out-of-range bit indexes. `SPINWAIT` requires callers to test the expression afterward; it does not report timeout itself.

## Test/Build Signals
Build with and without `DEBUG`. Tests should exercise queue limits, all enqueue/dequeue paths, bitfield set/get helpers, bitmap operations, spin-wait timeout behavior under a controllable expression, and no-op debug builds.
