# Research: sources/linux/net/dsa/tag_ksz.c

## Purpose
This file implements Microchip KSZ family tail taggers for KSZ8795, KSZ9477, KSZ9893, and LAN937X devices. It handles simple tail tags, priority bits, override/lookup bits, optional PTP timestamp tags, and deferred transmit for timestamped packets.

## Important APIs/Data Structures
- `struct ksz_tagger_private` stores exported tagger data, hardware timestamp state, and a `kthread_worker` for deferred TX.
- `ksz_hwtstamp_set_state()` is exported through `struct ksz_tagger_data` for switch driver control.
- `ksz_common_rcv()` centralizes source-port lookup, tail trimming, and offload marking.
- Family-specific ops are `ksz8795_netdev_ops`, `ksz9477_netdev_ops`, `ksz9893_netdev_ops`, and `lan937x_netdev_ops`.

## Control Flow
- Connect allocates private tagger state, starts a per-switch TX worker, exports the timestamp state callback, and attaches private data to `ds->tagger_data`.
- KSZ8795 TX appends a one-byte port mask and optional link-local override; RX decodes a one-byte source port.
- KSZ9477/KSZ9893/LAN937X TX may append a 4-byte PTP timestamp field, encodes port mask and priority, sets override bits for link-local traffic, and may defer TX when a timestamp clone exists.
- RX for timestamp-capable families linearizes, decodes source port, optionally decodes the 4-byte PTP timestamp, trims the tail, and records timestamp data in skb control block.

## Dependencies
- Uses `linux/dsa/ksz_common.h`, PTP classification helpers, Ethernet helpers, DSA core helpers, and local `tag.h`.
- Depends on switch-driver-provided deferred transmit work functions through `ksz_tagger_data`.

## Integration Points
- Registers four tag protocols through `module_dsa_tag_drivers()`.
- PTP integration uses `KSZ_SKB_CB()` for timestamp and correction metadata and a worker that calls into switch-specific deferred transmit logic.
- Bridge integration is through `dsa_default_offload_fwd_mark()` in `ksz_common_rcv()`.

## Risks
- Tail taggers require software checksum completion before appending tag bytes; all TX paths handle this but regressions are high impact.
- Deferred TX returns `NULL` after queueing work, relying on `dsa_user_xmit()` refcount behavior.
- Timestamp correction logic mutates PTP correction fields and UDP checksums; malformed PTP packets fall through to zero timestamp tags.
- Family-specific bit layouts are similar but not identical, increasing risk of cross-family mistakes.

## Test/Build Signals
- Build coverage should include all four registered protocols and timestamp-capable paths.
- Runtime tests should cover checksum-partial frames, link-local override, priority mapping, PTP timestamp enable/disable, deferred TX, and source-port decode for each family.
- Packet length and tail trimming should be checked for one-byte, two-byte, and timestamp-extended tags.
