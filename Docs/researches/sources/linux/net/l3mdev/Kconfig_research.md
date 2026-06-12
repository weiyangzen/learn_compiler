# Research: sources/linux/net/l3mdev/Kconfig

## Purpose
This Kconfig entry exposes support for Layer 3 master devices, the core glue used by routing domains such as VRF.

## Important APIs/data structures
The sole symbol is `NET_L3_MASTER_DEV`, a boolean option named "L3 Master device support". It depends on either `INET` or `IPV6`.

## Control flow
When IPv4 or IPv6 networking is enabled, the option can be selected to compile the l3mdev core. If neither stack is enabled, the option is hidden and the associated object is not useful to route lookup code.

## Dependencies
The symbol depends on IP routing infrastructure from the IPv4 or IPv6 stack. The implementation side uses netdevice L3 master/slave markers and FIB rule support.

## Integration points
This option enables the l3mdev implementation built by `net/l3mdev/Makefile`. Drivers and virtual devices such as VRF use the resulting exported helpers to connect master devices to route-table lookup paths.

## Risks
Disabling this option removes routing-domain glue for L3 master devices. Broadening dependencies without matching route/FIB support would expose build paths that cannot satisfy the implementation's networking symbols.

## Test/build signals
Kconfig tests should cover `INET=y`, `IPV6=y`, both disabled, and consumers such as VRF. Build signals include `l3mdev.o` being compiled when the symbol is enabled.
