# Research: sources/linux/net/sctp/offload.c

## Purpose

`offload.c` registers SCTP GSO offload support for IPv4 and IPv6 and provides segmentation-time checksum handling. It lets large SCTP packets be segmented by the stack or device while preserving SCTP CRC correctness.

## Important APIs/Data Structures

- `sctp_gso_segment()` is the `net_offload` GSO callback for SCTP.
- `sctp_gso_make_checksum()` computes the SCTP CRC after resetting skb checksum metadata and preserving GSO control-block checksum fields needed for UDP tunnel checksums.
- `sctp_offload` and `sctp6_offload` register identical callbacks for IPv4 and IPv6.
- `sctp_offload_init()` installs offload handlers with `inet_add_offload()` and `inet6_add_offload()`, rolling back IPv4 registration if IPv6 registration fails.

## Control Flow

The GSO callback first rejects non-SCTP-GSO skbs and pulls the SCTP common header. If the skb is already acceptable for the provided features, it recalculates `gso_segs` by counting inline chunks plus fragments and returns `NULL` to indicate no software segmentation. Otherwise it calls `skb_segment()` with hardware checksum support and without scatter-gather. If the resulting segments need software SCTP CRCs, it iterates the segment chain and writes `sctphdr.checksum` using `sctp_gso_make_checksum()`.

## Dependencies

This file depends on Linux GSO/skb APIs, SCTP checksum helpers, IPv4/IPv6 offload registration APIs, and SCTP skb type detection through `skb_is_gso_sctp()`.

## Integration Points

- Initialized from `sctp_init()` in `protocol.c`.
- Complements transmit packet packing in `output.c`, which can mark SCTP packets as GSO and set partial SCTP CRC offload metadata.
- Supports both native SCTP and SCTP-over-UDP cases where UDP tunnel checksum metadata may be needed.

## Risks

The key risk is checksum correctness across hardware capabilities, software segmentation, UDP encapsulation, and SCTP CRC offload availability. The function mutates skb data pointer state with `__skb_pull()`, so it must match GSO layer expectations. Segment count calculation for trusted versus untrusted GSO skbs must stay consistent with frag-list layout.

## Test/Build Signals

Build coverage requires SCTP and GSO/offload networking support. Runtime tests should send large SCTP messages over devices with and without `NETIF_F_SCTP_CRC`, with and without GSO support, and with UDP encapsulation enabled. Packet capture should show valid SCTP CRCs on all final segments.
