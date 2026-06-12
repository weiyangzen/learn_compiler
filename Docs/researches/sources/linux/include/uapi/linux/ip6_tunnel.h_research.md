# Research: sources/linux/include/uapi/linux/ip6_tunnel.h

## Purpose
`ip6_tunnel.h` defines the UAPI configuration structures and flags for IPv6 tunnel devices. It covers tunnel endpoint addresses, encapsulation limits, flow labels, traffic class behavior, link binding, and optional fwmark behavior.

## Important APIs/Data Structures
The primary structures are `struct ip6_tnl_parm` and `struct ip6_tnl_parm2`. Both carry a tunnel name, link index, protocol, encapsulation limit, hop limit, flow info, local and remote `in6_addr` endpoints, and flag bits. `ip6_tnl_parm2` adds `fwmark`. Flags include ignoring encapsulation limit, using original traffic class or flow label, MIP6 device mode, DSCP receive-copy behavior, original fwmark use, and allowing local/remote overlap.

## Control Flow
User space configures a tunnel by filling one of the parameter structures and passing it through tunnel management paths outside this header. Packet transmit behavior then derives encapsulation metadata from the fixed fields and flag choices, while receive handling applies DSCP and endpoint validation semantics implied by the same flags.

## Dependencies
The header includes `<linux/types.h>`, `<linux/if.h>` for `IFNAMSIZ`, and `<linux/in6.h>` for `struct in6_addr`.

## Integration Points
It integrates with IPv6 tunnel netdevices, iproute2 tunnel commands, MIPv6-related paths, policy routing via marks, and IPv6 encapsulation/decapsulation code.

## Risks
The two structures are similar but not identical; callers that need fwmark support must use `ip6_tnl_parm2`. Misconfigured flow info, original traffic class/flow label flags, or local/remote allowance can produce routing loops, policy mismatch, or unexpected DSCP propagation.

## Test/Build Signals
Build tests should include both structures and flag constants. Runtime checks should create tunnels with explicit and inherited traffic class/flow labels, verify fwmark-aware routing when using `ip6_tnl_parm2`, and confirm endpoint validation for local/remote address combinations.
