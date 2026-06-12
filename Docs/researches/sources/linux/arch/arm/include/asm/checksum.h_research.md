# Research: sources/linux/arch/arm/include/asm/checksum.h

## Purpose
Provides ARM-optimized checksum helpers for IP, TCP/UDP pseudo-headers, user-copy-plus-checksum, and IPv6 checksum folding.

## Important APIs/data structures
- External helpers `csum_partial()`, `csum_partial_copy_nocheck()`, `csum_partial_copy_from_user()`, `__csum_ipv6_magic()`.
- Inline frontends `csum_and_copy_from_user()`, `csum_fold()`, `ip_fast_csum()`, `csum_tcpudp_nofold()`, `csum_tcpudp_magic()`, `ip_compute_csum()`, `csum_ipv6_magic()`.
- Capability markers `_HAVE_ARCH_COPY_AND_CSUM_FROM_USER`, `_HAVE_ARCH_CSUM_AND_COPY`, `_HAVE_ARCH_IPV6_CSUM`.

## Control flow
The inlines use ARM arithmetic/rotate sequences to fold 32-bit partial sums into 16-bit checksums and to efficiently add pseudo-header fields. `csum_and_copy_from_user()` first checks `access_ok()` before delegating to the exception-safe copy-and-checksum routine. `ip_fast_csum()` unrolls the common IPv4 header checksum path around 32-bit loads and carry propagation.

## Dependencies
Depends on networking types from `linux/in6.h`, userspace access validation from `linux/uaccess.h`, and out-of-line checksum implementations elsewhere in the ARM tree.

## Integration points
Serves the networking stack and any code needing architecture-optimized Internet checksum routines on ARM32.

## Risks
Checksum code is performance-critical and can fail silently if carry handling or endian rotation is wrong. The user-copy variant must preserve fault semantics correctly while returning a meaningful checksum result.

## Test/build signals
Build signal is generic network stack integration through the `_HAVE_ARCH_*` markers. Runtime validation comes from protocol checksums and networking self-tests.
