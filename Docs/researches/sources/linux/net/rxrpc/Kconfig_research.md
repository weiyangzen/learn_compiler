# Research: sources/linux/net/rxrpc/Kconfig

## Purpose
This Kconfig file defines build-time options for the AF_RXRPC socket family, IPv6 transport support, packet loss or receive-delay injection, dynamic debugging, security classes, and the rxperf test service.

## Important APIs and Data Structures
- `config AF_RXRPC` enables the RxRPC session socket implementation and selects crypto, key, and UDP tunnel support.
- `config AF_RXRPC_IPV6` adds IPv6 UDP transport support.
- `config AF_RXRPC_INJECT_LOSS` and `config AF_RXRPC_INJECT_RX_DELAY` enable test/fault-injection behavior.
- `config AF_RXRPC_DEBUG` enables runtime-controllable debugging.
- `config RXKAD` and `config RXGK` select Kerberos and GSSAPI security dependencies.
- `config RXPERF` builds the rxperf test service.

## Control Flow
Kconfig gates all nested options behind `AF_RXRPC`. Security options select the crypto algorithms they require. Delay injection depends on sysctl support because its runtime value is exposed through sysctl. `RXPERF` is independent within the AF_RXRPC menu and can be built as a test service.

## Dependencies
The core depends on `INET`. Security options depend on the kernel crypto and key-retention infrastructure. IPv6 support depends on `IPV6`; delay injection depends on `SYSCTL`.

## Integration Points
The selected symbols control object lists in `net/rxrpc/Makefile` and preprocessor paths in files such as `af_rxrpc.c`. Documentation references point users to `Documentation/networking/rxrpc.rst`.

## Risks
Security configuration pulls in many crypto dependencies, especially for RxGK. Optional IPv6 changes address validation and socket creation behavior. Fault injection options intentionally alter packet timing or delivery and should not be confused with production behavior.

## Test and Build Signals
Build matrix signals include `AF_RXRPC=m/y`, IPv4-only vs IPv6, with RXKAD, with RXGK, with sysctl delay injection, and with `RXPERF`. Runtime signals include PF_RXRPC socket creation, key type registration for selected security classes, sysctl entries when enabled, and rxperf service availability when built.
