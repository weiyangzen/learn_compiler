# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_mdb_host.sh

## Purpose
This selftest verifies host MDB entries added to the bridge device itself. It checks that IPv4, IPv6, and L2 multicast groups can be added to and deleted from `br0` as host entries with the expected temporary or permanent state.

## Important APIs and Data Structures
The single test is `mdb_add_del_test`, which calls `do_mdb_add_del` for `225.1.2.3`, `ff02::42`, and `01:00:01:c0:ff:ee`. The bridge topology is minimal: one host interface and one switch port enslaved to `br0`. Key APIs are `bridge mdb add`, `bridge mdb show`, `bridge mdb del`, `grep`, and `check_err`/`check_err_fail`.

## Control Flow
`setup_prepare` maps `h1` and `swp1`, prepares the VRF environment, configures host addresses, and creates `br0` with multicast snooping enabled. `do_mdb_add_del` adds a group on `port br0`, confirms the expected flag appears in `bridge mdb show`, deletes the entry, and confirms the group disappears. `mdb_add_del_test` runs this flow for MAC, IPv4, and IPv6 groups before cleanup tears down the bridge and VRF state.

## Dependencies
The file sources `lib.sh` and relies on iproute2 bridge MDB commands, VRF helpers, and `grep`. No external traffic generator is needed.

## Integration Points
It targets host MDB entry handling in the bridge MDB netlink path and complements broader MDB forwarding tests by isolating bridge-port add/delete semantics.

## Risks
The test assumes iproute2 accepts host MDB entries with `port br0`. Output parsing is plain text and may be sensitive to bridge command formatting changes.

## Test/Build Signals
Success means all three multicast address families can be programmed as bridge-local MDB entries, reported with correct state, and removed cleanly.
