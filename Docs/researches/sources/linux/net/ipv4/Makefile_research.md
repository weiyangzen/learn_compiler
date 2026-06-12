# Research: sources/linux/net/ipv4/Makefile

## Purpose
This Makefile defines the IPv4 networking object graph for Kbuild. It lists the core built-in INET objects and conditionally adds tunnel, XFRM/IPsec, diagnostic, congestion-control, BPF, NetLabel, and netfilter-related objects.

## Important APIs and Data Structures
- `obj-y` includes core IPv4 stack objects such as routing, IP input/output, TCP, UDP, ARP, ICMP, AF_INET, multicast, FIB, datagram, raw, ping, and tunnel core support.
- `obj-$(CONFIG_INET_AH) += ah4.o` builds the IPv4 AH transform.
- `obj-$(CONFIG_NETLABEL) += cipso_ipv4.o` builds CIPSO/IPv4 support.
- `ifeq ($(CONFIG_BPF_JIT),y)` gates `bpf_tcp_ca.o` further behind `CONFIG_BPF_SYSCALL`.
- Composite objects such as `gre-y`, `fou-y`, and `udp_tunnel-y` group multi-file features.

## Control Flow
There is no runtime control flow. Kbuild expands unconditional and conditional object lists from the current `.config`. The final `ifeq` means BPF TCP congestion-control struct ops are compiled only when BPF syscall support is enabled and the JIT is built in.

## Dependencies
The file depends on Kconfig symbols from the IPv4 Kconfig and broader networking configuration. It assumes source files for all listed objects exist in `net/ipv4` or subdirectories.

## Integration Points
The Makefile links files in this work item into the stack: `datagram.o`, `arp.o`, and `af_inet.o` are core `obj-y`; `ah4.o` follows `CONFIG_INET_AH`; `cipso_ipv4.o` follows `CONFIG_NETLABEL`; `bpf_tcp_ca.o` follows BPF syscall plus JIT.

## Risks
Conditional build logic can hide compile errors unless the relevant configs are tested. The BPF TCP CA condition is stricter than `CONFIG_BPF_SYSCALL` alone, so configurations without `CONFIG_BPF_JIT=y` will not compile that file. Object ordering in `obj-y` can matter for initialization ordering when initcalls interact, though most runtime ordering is handled by initcall levels.

## Test and Build Signals
Build matrices should include all core IPv4 objects plus configurations enabling `INET_AH`, `NETLABEL`, `BPF_SYSCALL` with `BPF_JIT=y`, and representative tunnel/diagnostic/congestion-control modules. Missing source/object names or unresolved symbols are the primary signals from this file.
