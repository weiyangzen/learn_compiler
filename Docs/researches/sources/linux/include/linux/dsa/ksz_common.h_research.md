# Research: sources/linux/include/linux/dsa/ksz_common.h

## Purpose
This header provides shared Microchip KSZ DSA tagger data structures and timestamp helpers.

## Important APIs/data structures
- `KSZ_TSTAMP_SEC_MASK` and `KSZ_TSTAMP_NSEC_MASK` define the KSZ 2-bit seconds plus 30-bit nanoseconds timestamp layout.
- `ksz_decode_tstamp()` converts the packed timestamp to `ktime_t`.
- `struct ksz_deferred_xmit_work` carries a DSA port, skb, and kthread work item for deferred transmit.
- `struct ksz_tagger_data` holds tagger callbacks for transmit work and hardware timestamp state.
- `struct ksz_skb_cb` stores per-skb clone, PTP type, correction flag, and timestamp.
- `KSZ_SKB_CB()` and `ksz_tagger_data()` provide typed accessors.

## Control flow
Tagger paths stash KSZ-specific metadata in `skb->cb`, schedule deferred transmit work when needed, toggle timestamping through tagger callbacks, and decode hardware timestamps on completion or receive paths.

## Dependencies
It depends on `net/dsa.h`, skb and kthread work types through that networking context, field extraction macros, `NSEC_PER_SEC`, and `ktime_t` conversion helpers.

## Integration points
It is shared between Microchip KSZ switch drivers and DSA taggers, especially PTP/timestamping and deferred transmit handling.

## Risks
`skb->cb` storage is shared with other networking users, so layout conflicts are possible if not coordinated. Timestamp decoding assumes the documented KSZ split, not a flat nanosecond counter. Callback pointers must be initialized before use.

## Test/build signals
Build coverage comes from KSZ tagger/driver code. Runtime signals include correct PTP timestamps, deferred transmit execution, and stable tagger callback behavior.
