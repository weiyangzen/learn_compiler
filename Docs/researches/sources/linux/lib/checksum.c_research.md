# Research: sources/linux/lib/checksum.c

## Purpose
`checksum.c` provides generic IP/TCP/UDP checksum routines for architectures that do not override them.

## Important APIs and Data Structures
- Exported APIs when not arch-provided: `ip_fast_csum()`, `csum_partial()`, `ip_compute_csum()`, and `csum_tcpudp_nofold()`.
- Internal helper: `do_csum()` computes the folded 16-bit one's-complement checksum over a byte buffer.

## Control Flow
`do_csum()` handles odd initial alignment, processes aligned 16-bit and 32-bit chunks with carry folding, handles trailing bytes with endian-specific placement, folds to 16 bits, and swaps result bytes if the input started on an odd address. Public helpers complement or combine this result for IP headers, partial checksums, and pseudo-header checksums.

## Dependencies
The file depends on network checksum types from `net/checksum.h`, byteorder macros, export support, and optional arch definitions of the same routines.

## Integration Points
Networking stacks call these helpers for IP header checksums and transport pseudo-header checksums. Architectures can provide optimized assembly versions through preprocessor definitions.

## Risks
- Unaligned access behavior is architecture-sensitive; this generic version contains alignment handling but still casts to `unsigned short *` and `unsigned int *` after alignment checks.
- Length contracts matter: `csum_partial()` expects even lengths except for final fragments.
- Endian handling must match network checksum semantics.

## Test/Build Signals
- Build on little-endian and big-endian targets, with and without arch overrides.
- Tests should compare against known checksum vectors for odd/even lengths, odd/even buffer alignment, incremental `csum_partial()` chaining, and TCP/UDP pseudo-header checksums.
