# Research: sources/linux/include/net/sctp/checksum.h

## Purpose
This header provides the inline SCTP CRC32c checksum computation helper.

## Important APIs/data structures
- `sctp_compute_cksum(const struct sk_buff *skb, unsigned int offset)` returns the little-endian SCTP checksum for the packet data starting at the SCTP header offset.
- It uses `struct sctphdr` from `<linux/sctp.h>` and `skb_crc32c()`.

## Control flow
The helper saves the current SCTP checksum field, temporarily writes zero as required by the SCTP checksum algorithm, computes inverted CRC32c over the skb region from `offset` to `skb->len`, restores the old checksum, and returns the new checksum in little-endian form.

## Dependencies
The header depends on Linux integer types, SCTP header definitions, `sk_buff`, CRC32c skb helpers, and endian conversion helpers.

## Integration points
It is used by SCTP transmit and receive validation paths that need the wire-format checksum. The helper operates directly on skb data and therefore sits below chunk parsing.

## Risks
Callers must provide an offset that points to a writable linear SCTP header. The temporary checksum mutation must not race with other users of the same skb data. Incorrect offset or skb length produces invalid checksum coverage.

## Test/build signals
Checksum-enabled SCTP packet transmit/receive paths should compile this inline. Runtime signals include accepting valid SCTP packets, rejecting corrupted checksums, and checksum behavior when `sctp_checksum_disable` is false.
