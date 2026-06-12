# Research: sources/linux/include/uapi/linux/amt.h

## Purpose
`amt.h` defines rtnetlink attributes for Automatic Multicast Tunneling interfaces. It describes tunnel mode and per-link configuration keys.

## Important APIs/Data Structures
`enum ifla_amt_mode` defines gateway and relay modes. The attribute enum covers discovery IP, relay IP, gateway IP, link, local and remote IPs, tunnel id, mode, source and destination ports, maximum tunnels, and maximum groups. `IFLA_AMT_MAX` bounds the attribute set.

## Control Flow
Userspace creates or changes an AMT netdevice through rtnetlink, supplying `IFLA_AMT_*` attributes. The kernel validates mode, addresses, ports, and resource limits before configuring the tunnel.

## Dependencies
The header is a pure enum/macro UAPI surface with no includes.

## Integration Points
It integrates `ip link`/rtnetlink tooling with the kernel AMT tunnel driver.

## Risks
Attribute numbering is ABI-stable and must not be reordered. Misconfigured relays, ports, or limits can break multicast delivery or create unexpected exposure.

## Test/Build Signals
Signals include iproute2 build coverage, rtnetlink policy tests, creation/deletion of gateway and relay AMT links, and invalid attribute negative tests.
