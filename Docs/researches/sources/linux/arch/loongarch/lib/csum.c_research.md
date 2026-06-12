# Research: sources/linux/arch/loongarch/lib/csum.c

## Purpose
This file provides optimized checksum routines for LoongArch, including the generic buffer checksum core and the IPv6 pseudo-header checksum helper.

## Important APIs/Data Structures
The main exported API is `csum_ipv6_magic()`. The local engine is `do_csum(const unsigned char *buff, int len)`, supported by the carry-preserving helper `accumulate(u64 sum, u64 data)`.

## Control Flow
`do_csum()` explicitly disables KASAN instrumentation, checks the buffer manually, aligns the input downward, handles a shifted head fragment, processes the bulk with 128-bit loads and folding, handles the tail by masking over-read bytes, and then folds the accumulated sum to 16 bits. `csum_ipv6_magic()` separately combines source/destination IPv6 addresses, payload length, protocol, and existing partial checksum.

## Dependencies
It depends on KASAN read checking, compiler support for `__uint128_t`, generic networking checksum helpers, and endian helpers like `htonl()`. The implementation is adapted from Arm code and assumes 64-bit-friendly code generation.

## Integration Points
Networking code uses `do_csum()` and `csum_ipv6_magic()` through the normal checksum call graph. This file is the LoongArch-specific optimized implementation replacing generic fallbacks on 64-bit builds.

## Risks
The logic intentionally over-reads within an aligned window, so the explicit KASAN handling is essential. Any mistake in head/tail masking or folding would create silent packet corruption rather than obvious crashes.

## Test/Build Signals
Build-time signals include working 128-bit integer support on the target compiler. Runtime validation comes from networking checksum correctness, especially odd alignments and IPv6 pseudo-header verification.
