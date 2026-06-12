# Research: sources/linux/tools/testing/selftests/net/forwarding/router_bridge_pvid_vlan_upper.sh

## Purpose
This test validates routing through a VLAN upper on a bridge whose self VLAN is configured as a PVID. It checks that moving the PVID state off and back onto the bridge self entry does not break IPv4 or IPv6 forwarding through the VLAN upper.

## Important APIs/Data Structures
The script uses `ALL_TESTS` with baseline pings, `shuffle_pvid`, and repeat pings. It creates a VLAN-aware bridge with `vlan_default_pvid 0`, adds bridge self VLAN 10 as `pvid untagged`, and uses VLAN upper addressing for routed connectivity. Main functions are `h1_create`, `h2_create`, `router_create`, `shuffle_pvid`, and ping helpers.

## Control Flow
Setup creates two host VRFs, creates the router bridge, adds VLAN 10 membership on the bridge self and lower port, then waits. After initial reachability, `shuffle_pvid` deletes and re-adds the bridge self PVID and port VLAN, after which the same IPv4 and IPv6 pings are rerun.

## Dependencies
The test sources `lib.sh` and relies on bridge VLAN commands, VLAN upper creation, VRF helpers, forwarding enable/restore, and ping tools from the selftest framework.

## Integration Points
It probes the bridge VLAN self entry path used by upper VLAN devices on bridge masters. This is an integration point between bridge PVID semantics, VLAN upper devices, and L3 routing over the bridge master.

## Risks
Deleting the bridge self VLAN can temporarily invalidate the VLAN upper data path. Drivers that cache bridge VLAN information may not update the upper device path after the shuffle. Neighbor state can also mask short outages if tests are not timed around the mutation.

## Test/Build Signals
Successful IPv4 and IPv6 pings before and after `shuffle_pvid` are the main signals. The file is shell-only and reports through `EXIT_STATUS`.
