# Research: sources/linux/net/ipv4/netfilter/iptable_mangle.c

## Purpose
Provides the legacy IPv4 iptables `mangle` table for packet alteration across prerouting, input, forward, output, and postrouting hooks, including reroute handling for locally generated packets.

## Important APIs/Data Structures
Defines `packet_mangler`, an `xt_table` named `"mangle"` with all five IPv4 hooks and priority `NF_IP_PRI_MANGLE`. Runtime hook functions are `iptable_mangle_hook` and `ipt_mangle_out`; hook ops are stored in `mangle_ops`.

## Control Flow
Most hooks delegate directly to `ipt_do_table`. For `NF_INET_LOCAL_OUT`, `ipt_mangle_out` snapshots mark, source, destination, and TOS before table evaluation. If the packet is not dropped/stolen and any route-affecting field changed, it calls `ip_route_me_harder`; reroute failure converts the verdict to `NF_DROP_ERR`.

## Dependencies
Depends on `ip_tables.c`, `ip_route_me_harder` from IPv4 netfilter core, IPv4 header access, route infrastructure, x_tables templates, and per-net lifecycle.

## Integration Points
Hosts target modules such as `ECN` and match modules such as `rpfilter`. It is the table where packet modifications can affect routing decisions, especially on local output.

## Risks
Reroute detection must cover all fields that affect route lookup without over-dropping. Targets can rewrite skb data, so header pointers are refreshed after evaluation. Failure to reroute after mark/address/TOS changes can send packets on stale dst entries.

## Test/Build Signals
Runtime tests should modify mark, TOS, source, and destination in `OUTPUT` and confirm route recalculation; verify non-output hooks do not reroute; validate module load/unload and namespace teardown.
