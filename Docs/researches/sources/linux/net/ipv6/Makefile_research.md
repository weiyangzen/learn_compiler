# Research: sources/linux/net/ipv6/Makefile

## Purpose
This Makefile maps IPv6 Kconfig symbols to built-in objects, modules, and subdirectories for the Linux INET6 layer. It defines the core `ipv6.o` aggregate and optional IPv6 transform, tunnel, netfilter, routing, and extension modules.

## Important APIs/data structures
- `obj-$(CONFIG_IPV6) += ipv6.o` builds the core aggregate when IPv6 is enabled.
- `ipv6-y` lists mandatory core objects: address configuration, input/output, routing, UDP/TCP/raw/ICMP, multicast, reassembly, extension headers, datagram handling, flow labels, connection sockets, UDP offload, Segment Routing, fib notifier, RPL, and IOAM.
- `ipv6-$(CONFIG_...)` appends optional objects to the aggregate.
- Standalone module/object rules include `ah6.o`, `esp6.o`, `esp6_offload.o`, `ipcomp6.o`, `xfrm6_tunnel.o`, `tunnel6.o`, `mip6.o`, `ila/`, `ip6_vti.o`, `sit.o`, `ip6_tunnel.o`, `ip6_gre.o`, and `fou6.o`.

## Control flow
Kbuild first includes `ipv6.o` according to `CONFIG_IPV6`, then expands `ipv6-y` and conditional `ipv6-$(CONFIG_...)` members into that aggregate. Some objects are always built outside the aggregate (`addrconf_core.o`, `exthdrs_core.o`, `ip6_checksum.o`, `ip6_icmp.o`, `mcast_snoop.o` when IPv6 is non-empty), while others are conditional standalone modules. `obj-$(subst m,y,$(CONFIG_IPV6)) += inet6_hashtables.o` forces inet6 hashtables built-in when IPv6 is either built-in or modular.

## Dependencies
The Makefile depends on symbols defined in `sources/linux/net/ipv6/Kconfig` and broader networking symbols such as `CONFIG_INET`, `CONFIG_XFRM`, `CONFIG_NETFILTER`, `CONFIG_PROC_FS`, `CONFIG_SYN_COOKIES`, `CONFIG_NETLABEL`, `CONFIG_NET_UDP_TUNNEL`, and `CONFIG_TCP_AO`.

## Integration points
The object list is the build-side counterpart to IPv6 Kconfig. It integrates IPv6 core with XFRM6 policy/state/input/output/protocol, netfilter, procfs, Segment Routing, RPL, IOAM, UDP tunnel support, multicast snooping, and TCP-AO support. Subdirectory rules pull in IPv6 netfilter and ILA code.

## Risks
The main risk is mismatch between config symbols and object inclusion, especially for modular combinations. Objects appended to `ipv6-y` become part of the IPv6 aggregate, while `obj-$(CONFIG_...)` entries may become separate modules; moving an object between those styles changes linkage and initialization ordering. The `ifneq ($(CONFIG_IPV6),)` block ensures some support files only build when IPv6 is enabled in any form.

## Test/build signals
Build signals include successful `make net/ipv6/` under IPv6 built-in and modular configs, module generation for transform/tunnel options, inclusion of XFRM6 objects when `CONFIG_XFRM` is enabled, and absence of IPv6 objects when `CONFIG_IPV6` is disabled except shared core objects intentionally listed as `obj-y`.
