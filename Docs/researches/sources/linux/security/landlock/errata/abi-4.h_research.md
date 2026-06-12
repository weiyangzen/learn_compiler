# Research: sources/linux/security/landlock/errata/abi-4.h

## Purpose
Documents and registers Landlock erratum 1 for ABI 4: precise TCP socket identification for network access rights.

## Important APIs and Data Structures
- Emits `LANDLOCK_ERRATUM(1)` under the ABI-specific macro context from `errata.h`.
- The documentation describes avoiding restriction of non-TCP IPv4/IPv6 stream socket protocols by TCP access rights.

## Control Flow
The file is included into `landlock_errata_init[]` when `errata.h` processes ABI 4. Setup converts the entry into bit 0 of `landlock_errata`.

## Dependencies
Depends on `LANDLOCK_ERRATUM` and `LANDLOCK_ERRATA_ABI` from the including header.

## Integration Points
The semantic area is `net.c`, where `hook_socket_bind()` and `hook_socket_connect()` gate checks on `sk_is_tcp(sock->sk)`.

## Risks
Wrong erratum numbering would break userspace detection. The network hook must keep protocol filtering aligned with the documented erratum.

## Test/Build Signals
Runtime signal is bit 0 set in `landlock_errata` for kernels supporting ABI 4 or later. Network kselftests should verify non-TCP stream protocols are not restricted by TCP rights.
