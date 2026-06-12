# Research: sources/linux/net/tipc/Kconfig

## Purpose
This Kconfig file defines the Transparent Inter Process Communication protocol configuration and optional TIPC features. It controls whether the core TIPC protocol, InfiniBand media, UDP media, encryption, and diagnostic socket monitoring are built.

## Important APIs/Data Structures
The main symbol is `menuconfig TIPC`, a tristate depending on `INET`. Optional symbols are `TIPC_MEDIA_IB`, `TIPC_MEDIA_UDP`, `TIPC_CRYPTO`, and `TIPC_DIAG`. `TIPC_MEDIA_UDP` selects `NET_UDP_TUNNEL` and defaults to enabled when TIPC is enabled. `TIPC_CRYPTO` selects `CRYPTO`, `CRYPTO_AES`, and `CRYPTO_GCM` and defaults to enabled. `TIPC_DIAG` is a tristate depending on TIPC and defaults to enabled.

## Control Flow
There is no runtime control flow. Configuration choices determine which TIPC objects are compiled by the TIPC Makefile and which preprocessor blocks are active in the C sources.

## Dependencies
TIPC requires `INET`. InfiniBand media requires `INFINIBAND_IPOIB`. UDP media requires TIPC and pulls in UDP tunnel support. Crypto support requires TIPC and pulls in AEAD AES-GCM crypto primitives.

## Integration Points
The Kconfig symbols feed `sources/linux/net/tipc/Makefile`: `CONFIG_TIPC` builds `tipc.o`, media symbols add `udp_media.o` and `ib_media.o`, `CONFIG_SYSCTL` adds `sysctl.o`, `CONFIG_TIPC_CRYPTO` adds `crypto.o`, and `CONFIG_TIPC_DIAG` builds `tipc_diag.o`.

## Risks
Default-enabled UDP media and crypto increase feature surface for TIPC builds. The tristate core plus boolean feature symbols require care when TIPC is modular, because selected or dependent code must be link-compatible. User-facing tooling assumptions, such as iproute2 `tipc`, depend on netlink and crypto options matching runtime expectations.

## Test/Build Signals
Configuration tests should cover built-in and module TIPC, TIPC without optional media, TIPC with UDP and InfiniBand media, TIPC crypto selection, and diagnostic module builds. Runtime signals include module load, netlink family availability, media enablement, and `ss` support when `TIPC_DIAG` is enabled.
