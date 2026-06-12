# Research: sources/linux/arch/alpha/include/asm/checksum.h

## Purpose
This header declares Alpha-optimized checksum routines for IPv4, IPv6, and copy-and-checksum operations used by networking code.

## Important APIs/data structures
- `ip_fast_csum()`: optimized IPv4 header checksum.
- `csum_tcpudp_magic()` and `csum_tcpudp_nofold()`: pseudo-header checksum helpers.
- `csum_partial()`: rolling partial checksum over aligned buffers.
- `csum_and_copy_from_user()` and `csum_partial_copy_nocheck()`: copy-plus-checksum helpers.
- `ip_compute_csum()` and `csum_ipv6_magic()`.
- `csum_fold(__wsum)`: inline folding of a 32-bit partial checksum to `__sum16`.

## Control flow
Only `csum_fold()` contains executable logic here: it folds upper and lower 16-bit halves twice and returns the complemented result. The rest are architecture-specific extern declarations used by networking code.

## Dependencies
- `linux/in6.h` for IPv6 address types and checksum-related typedefs.
- User access annotations for copy-from-user checksum helpers.

## Integration points
- Consumed by generic network stack checksum paths and Alpha assembly/C implementations elsewhere.
- Included by `asm-prototypes.h` to expose these low-level helpers more broadly.

## Risks
- Callers are warned about alignment and even-length assumptions; violating them can hurt correctness or performance.
- Because the high-performance implementations are external, mismatched calling conventions would be catastrophic but are caught only indirectly.

## Test/build signals
- Build signal is successful network subsystem compilation on Alpha.
- Runtime validation comes from packet checksum correctness across IPv4, IPv6, TCP, and UDP traffic.
