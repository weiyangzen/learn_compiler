# Research: sources/linux/net/psp/Kconfig

## Purpose

`Kconfig` defines `INET_PSP`, the build option for kernel support of the PSP Security Protocol.

## Important APIs and Data Structures

The symbol is `config INET_PSP`, a boolean option named "PSP Security Protocol support". It depends on `INET` and selects `SKB_DECRYPTED`, `SKB_EXTENSIONS`, and `SOCK_VALIDATE_XMIT`.

## Control Flow

At configuration time, enabling `INET_PSP` includes the PSP core, netlink, and socket support objects from the PSP Makefile. Disabling it removes PSP encapsulation/receive support and related generic netlink management.

## Dependencies

The explicit dependency is IPv4/IPv6 internet networking via `INET`. Selected symbols indicate the implementation requires skb extensions to attach PSP receive metadata, decrypted skb marking, and socket transmit validation hooks.

## Integration Points

The Makefile consumes this symbol to build `psp.o`. The help text links to the PSP architecture specification and positions this as protocol support used by capable devices/drivers.

## Risks

This is a bool rather than tristate, so PSP is either built into the kernel or absent. Because it selects lower-level skb/socket features, enabling it changes core networking configuration and should be tested with drivers that register PSP devices.

## Test and Build Signals

Build validation should cover `INET_PSP=n` and `INET_PSP=y` with `INET=y`. Runtime signals include generic netlink PSP family registration, driver calls to PSP device registration APIs, transmit encapsulation, receive decapsulation, and socket association management.
