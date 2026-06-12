# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/one_armed_router.sh

## Purpose
Tests a one-armed router topology where packets ingress and egress the same bridge/RIF domain, requiring hardware forwarding while packets are also trapped for potential ICMP redirects.

## Important APIs and Data Structures
Creates H1/H2 dual-stack hosts, bridge `br0` over `swp1`/`swp2`, two IPv4 and two IPv6 addresses on the bridge RIF, and tests `ping_ipv4`, `ping_ipv6`, `fwd_mark_ipv4`, and `fwd_mark_ipv6`.

## Control Flow
Setup disables accept_redirects, enables forwarding, and builds the bridge router. Forward-mark tests install ingress and egress tc filters distinguishing software (`skip_hw`) and hardware (`skip_sw`) paths, send UDP traffic, and require ingress trap hits on `swp1`, no software forwarding on `swp2`, and hardware forwarding on `swp2`.

## Dependencies
Sources `tc_common.sh` and `lib.sh`; uses VRFs, `__addr_add_del`, tc flower, mausezahn, ping helpers, and sysctl helpers.

## Integration Points
Integrates bridge RIF forwarding, LBERROR trapping, and fwd mark behavior in mlxsw one-armed routing.

## Risks
The expected simultaneous trap and hardware-forward behavior is subtle; wrong tc skip flags can invert conclusions. Redirect sysctls must be restored. Dual-stack filters must stay aligned with generated UDP ports.

## Test/Build Signals
Signals are passing pings and exact tc packet counts for trap/software/hardware filters. Requires four interfaces.
