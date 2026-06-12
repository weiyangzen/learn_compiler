# Research: sources/linux/net/netfilter/nf_conntrack_seqadj.c

## Purpose
This file implements TCP sequence and acknowledgment adjustment for conntracks whose helpers or NAT hooks changed payload length. It records per-direction correction points and offsets, rewrites TCP sequence/ack numbers, adjusts SACK blocks, and exposes offset lookup for TCP validation.

## Important APIs/Data Structures
- `nf_ct_seqadj_init()` initializes sequence-adjust state for a first offset and sets `IPS_SEQ_ADJUST_BIT`.
- `nf_ct_seqadj_set()` records a correction position and updates before/after offsets for one direction.
- `nf_ct_tcp_seqadj_set()` convenience wrapper extracts TCP sequence from an IPv4 skb.
- `nf_ct_seq_adjust()` rewrites TCP `seq`, `ack_seq`, checksum, and SACK options.
- `nf_ct_seq_offset()` returns the active offset for a direction and sequence.
- `struct nf_conn_seqadj` contains two `struct nf_ct_seqadj` entries, one per direction.

## Control Flow
Offset setup ignores zero changes. `nf_ct_seqadj_set()` requires the seqadj extension and updates state under `ct->lock` only if the correction point advances or before/after offsets are still equal. Adjustment ensures the TCP header is writable, chooses before or after offset based on the correction point, updates sequence and checksum, then if ACK is present applies the reverse-direction offset and calls SACK adjustment.

SACK adjustment walks TCP options, validates option lengths, and rewrites each SACK block using the opposite direction's correction state while updating checksum fields.

## Dependencies
Dependencies include TCP header definitions, skb writability helpers, conntrack extension lookup, spinlocks on `ct->lock`, TCP sequence comparison helpers, and incremental checksum replacement.

## Integration Points
`nf_confirm()` and `nf_ct_helper()` call `nf_ct_seq_adjust()` after helpers run. TCP conntrack uses `nf_ct_seq_offset()` during window validation. NAT/helper modules call `nf_ct_seqadj_set()` or `nf_ct_tcp_seqadj_set()` after payload mangling.

## Risks
Missing seqadj extension setup only warns and returns success, so callers must add the extension before mangling. SACK option parsing returns failure on malformed options, causing helper confirmation paths to drop. The IPv4-specific convenience wrapper derives TCP offset with `ip_hdrlen()`, so non-IPv4 callers need the generic API.

## Test/Build Signals
Tests should cover payload expansion and shrink in both directions, ACK-only packets, SACK block rewrite, malformed SACK options, zero offset no-op, missing extension warning path, checksum correctness, and TCP window validation using adjusted offsets.
