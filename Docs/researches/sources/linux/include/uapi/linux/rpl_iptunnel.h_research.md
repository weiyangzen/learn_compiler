# Research: sources/linux/include/uapi/linux/rpl_iptunnel.h

## Purpose
`rpl_iptunnel.h` defines netlink attributes for configuring RPL IPv6 tunnel encapsulation through the Linux lightweight tunnel infrastructure.

## Important APIs/Data Structures
The exported enum defines `RPL_IPTUNNEL_SRH`, with `RPL_IPTUNNEL_MAX` as the attribute bound. The SRH attribute carries an RPL source routing header payload described by `rpl.h`.

## Control Flow
There is no code flow. Userspace supplies tunnel attributes over rtnetlink; the kernel validates the `RPL_IPTUNNEL_SRH` payload, stores the RPL source route information in tunnel state, and uses it when encapsulating packets.

## Dependencies
The header depends on `linux/rpl.h` for the RPL source routing header definition and on the generic rtnetlink attribute model used by lightweight tunnels.

## Integration Points
It integrates route configuration tools with IPv6 RPL lightweight tunnel support. The attribute is used in route add/change flows that install encapsulation metadata for matching traffic.

## Risks
The main risk is accepting malformed or inconsistent source routing headers from netlink. Attribute length validation must match the variable RPL header length, and userspace must not assume support without checking kernel capabilities.

## Test/Build Signals
Signals include route netlink tests that install and dump RPL tunnel attributes, validation failures for truncated SRHs, and packet tests confirming configured RPL source routes appear in encapsulated IPv6 traffic.

