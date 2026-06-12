# Research: sources/linux/net/handshake/Makefile

## Purpose
Defines build composition for the generic netlink handshake service and its optional KUnit test.

## Important APIs/Data Structures
- `obj-y += handshake.o` makes the handshake core built into the networking objects.
- `handshake-y := alert.o genl.o netlink.o request.o tlshd.o trace.o` lists component objects linked into `handshake.o`.
- `obj-$(CONFIG_NET_HANDSHAKE_KUNIT_TEST) += handshake-test.o` gates unit tests.

## Control Flow
The Makefile has no runtime flow. Build flow links TLS alert helpers, generated generic-netlink family definitions, request lifecycle management, TLS handshake adapter, and tracepoint definitions into the core handshake object.

## Dependencies
- Kbuild variables and `CONFIG_NET_HANDSHAKE_KUNIT_TEST`.
- Source files in this same directory named by `handshake-y`.

## Integration Points
- Determines that the generic handshake service is always part of the selected net build context here, while tests are optional.
- The listed object order ensures generated netlink family and trace definitions are compiled with the core service.

## Risks
- Adding a new handshake source file requires updating `handshake-y`; otherwise exported APIs may compile but not link.
- Optional tests depend on Kconfig selecting `CONFIG_NET_HANDSHAKE_KUNIT_TEST`.

## Test/Build Signals
- Primary signal is successful linkage of `handshake.o`.
- KUnit test object builds only when `CONFIG_NET_HANDSHAKE_KUNIT_TEST` is enabled.
