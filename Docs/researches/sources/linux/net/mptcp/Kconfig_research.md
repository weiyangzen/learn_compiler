# Research: sources/linux/net/mptcp/Kconfig

## Purpose

`Kconfig` defines the build-time feature switches for Multipath TCP. It controls whether the MPTCP core is compiled, whether diagnostic support follows inet_diag, whether IPv6 support is available, and whether KUnit tests for MPTCP helper code are built.

## Important APIs/Data Structures

- `CONFIG_MPTCP` enables the core MPTCP implementation and selects skb extensions plus SHA-256 crypto helpers.
- `CONFIG_INET_MPTCP_DIAG` enables MPTCP socket diagnostics when `INET_DIAG` is available.
- `CONFIG_MPTCP_IPV6` enables IPv6 MPTCP support and requires built-in IPv6.
- `CONFIG_MPTCP_KUNIT_TEST` builds the crypto and token KUnit test modules.

## Control Flow

Kconfig first gates all subordinate options behind `if MPTCP`. Enabling `MPTCP` requires `INET` and selects the cryptographic and skb extension dependencies required by the source files. Diagnostic support defaults to the `INET_DIAG` setting. IPv6 support defaults to yes only when IPv6 is built in. KUnit tests default to `KUNIT_ALL_TESTS` but can also be selected manually in development builds.

## Dependencies

The core depends on `INET`. It selects `SKB_EXTENSIONS`, `CRYPTO_LIB_SHA256`, and `CRYPTO_LIB_UTILS` because MPTCP carries per-skb mapping metadata and uses SHA-256/HMAC for keys and joins. Diagnostics depend on `INET_DIAG`, IPv6 depends on `IPV6=y`, and tests depend on `KUNIT`.

## Integration Points

These symbols drive `sources/linux/net/mptcp/Makefile`, conditional IPv6 code in MPTCP sources, diagnostic module compilation, and the KUnit test objects. They also shape sysctl/runtime behavior by determining which MPTCP code is present.

## Risks

`MPTCP_IPV6` requires built-in IPv6 rather than modular IPv6, so configurations with IPv6 as a module will not get MPTCP IPv6 support. Test code is not intended for production builds. Missing selected crypto or skb extension dependencies would break the core, but Kconfig selects them explicitly.

## Test/Build Signals

Build signals include `CONFIG_MPTCP=y`, `CONFIG_INET_MPTCP_DIAG=m/y`, `CONFIG_MPTCP_IPV6=y` with built-in IPv6, and `CONFIG_MPTCP_KUNIT_TEST=m/y`. Expected artifacts are the MPTCP core object, optional `mptcp_diag`, and optional KUnit test modules.
