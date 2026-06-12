# Research: sources/linux/include/net/checksum.h

## Purpose
`checksum.h` provides generic Internet checksum helpers for IP, TCP, UDP, pseudo-header updates, skb checksum adjustment, and copy-with-checksum fallbacks when an architecture does not provide optimized versions.

## Important APIs/data structures
Important inline APIs include `csum_and_copy_from_user`, `csum_and_copy_to_user`, `csum_partial_copy_nocheck`, `csum_add`, `csum_sub`, `csum16_add`, `csum16_sub`, `csum_shift`, `csum_block_add`, `csum_block_sub`, `csum_unfold`, `csum_replace_by_diff`, `csum_replace4`, `csum_replace2`, `csum_replace`, `remcsum_adjust`, `remcsum_unadjust`, and `wsum_negate`. External APIs include `inet_proto_csum_replace4`, `inet_proto_csum_replace16`, and `inet_proto_csum_replace_by_diff`.

## Control flow
Callers compute partial checksums, fold or unfold them, then incrementally update checksums when packet fields change. Copy helpers first copy user/kernel memory and return zero on copy failure. Remote checksum helpers remove the checksum contribution before a start offset, write the derived checksum into the packet, and provide a delta for reversal.

## Dependencies
The header depends on architecture checksum primitives from `asm/checksum.h`, byte-order types, `uaccess` fallbacks, skb declarations, and 1's-complement arithmetic conventions.

## Integration points
It is used by transport and network protocol code that edits headers, NAT/tunnel paths that adjust pseudo headers, and skb paths that need checksum-neutral packet transformations.

## Risks
Checksum arithmetic is sensitive to byte alignment, endian casts, carry handling, and zero checksum representation (`CSUM_MANGLED_0`). Copy helpers return zero both for checksum value zero and failure, so callers must follow established kernel conventions.

## Test/build signals
Build signals include architecture-specific defines such as `_HAVE_ARCH_COPY_AND_CSUM_FROM_USER`, `HAVE_CSUM_COPY_USER`, `HAVE_ARCH_CSUM_ADD`, and `HAVE_ARCH_CSUM_SHIFT`. Runtime validation is normally indirect through protocol checksum tests, packet forwarding, NAT, tunneling, and skb checksum selftests.
