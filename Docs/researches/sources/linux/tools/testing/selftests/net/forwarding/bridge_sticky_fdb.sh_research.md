# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_sticky_fdb.sh

## Purpose
This selftest verifies sticky FDB behavior on a bridge. It ensures a sticky static entry remains associated with the configured bridge port even after traffic with that source MAC arrives from another host.

## Important APIs and Data Structures
The single test is `sticky`. It uses `TEST_MAC=de:ad:be:ef:13:37`, a two-port bridge `br0`, and direct `bridge fdb` commands. The validation uses `bridge -j fdb show br br0 brport $swp1` and `jq` to find the MAC on the original port.

## Control Flow
Setup maps two host/switch pairs, creates `br0`, enslaves `swp1` and `swp2`, and brings both host and switch interfaces up. The test adds a sticky static FDB entry on `swp1`, attempts to delete an equivalent VLAN-qualified record, sends an ARP frame from `h2` using the same source MAC, and checks that the FDB still contains the MAC on `swp1`. Cleanup removes the bridge and lowers all links.

## Dependencies
The file sources `lib.sh` and relies on `bridge fdb` sticky support, mausezahn (`$MZ`), JSON bridge output, and `jq`.

## Integration Points
It targets the bridge FDB learning path and its interaction with sticky/static attributes, complementing broader bridge learning tests.

## Risks
The attempted delete includes `vlan 1`; behavior can differ when VLAN filtering defaults or bridge output schema change. Hardware-offloaded FDB behavior must mirror software sticky semantics.

## Test/Build Signals
Passing means a sticky FDB entry cannot be roamed by subsequent data-plane learning from another port.
