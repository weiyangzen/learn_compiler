# Research: sources/linux/arch/powerpc/include/asm/checksum.h

## Purpose
Provides PowerPC-optimized checksum helpers for IPv4, IPv6, and TCP/UDP pseudo-header processing, including copy-and-checksum user helpers.

## Important APIs/data structures
Key entry points are `csum_partial_copy_generic()`, `csum_and_copy_from_user()`, `csum_and_copy_to_user()`, `csum_fold()`, `csum_tcpudp_nofold()`, `csum_tcpudp_magic()`, `csum_add()`, `csum_partial()`, `ip_fast_csum()`, and `ip_compute_csum()`. The header exports `_HAVE_ARCH_*` capability macros to networking code.

## Control flow
Fast paths are selected by compile-time constants and word alignment. Small constant lengths are folded inline through repeated `csum_add()`, 4-byte-multiple buffers route through `ip_fast_csum_nofold()`, and everything else falls back to `__csum_partial()`. User copy helpers gate the generic copy/checksum routine with scoped user-access probes and return zero on fault.

## Dependencies
Depends on `linux/bitops.h`, `linux/in6.h`, and `linux/uaccess.h`, plus architecture-specific instructions and endianness/word-size branches.

## Integration points
Consumed by the networking stack, socket checksum call sites, and generic code checking `HAVE_ARCH_CSUM_*` macros. IPv6 callers use the declared `csum_ipv6_magic()`.

## Risks
Correctness depends on endianness, alignment, and the "even length except last fragment" contract. Returning zero on user-access fault is a narrow ABI choice that callers must interpret correctly.

## Test/build signals
Build signals include networking compilation against the `_HAVE_ARCH_*` macros. Runtime confidence comes from packet checksum validation, loopback/selftests, and fault-path behavior for user copies.
