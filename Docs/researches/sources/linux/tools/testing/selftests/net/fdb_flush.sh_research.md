# Research: sources/linux/tools/testing/selftests/net/fdb_flush.sh

## Purpose
`fdb_flush.sh` validates bridge and VXLAN forwarding database flush behavior across supported filter arguments. It verifies flush by device, VNI, source VNI, UDP port, destination IP, nexthop ID, state, flags, combinations of arguments, remote attributes, bridge VLANs, and mixed bridge/VXLAN master/self behavior.

## Important APIs/data structures
The script defines `FLUSH_BY_STATE_TESTS`, `FLUSH_BY_FLAG_TESTS`, and the full `TESTS` list. MAC pools `MAC_POOL_1` and `MAC_POOL_2` provide controlled FDB entries. Helpers include `run_cmd`, `log_test`, `fdb_add_mac_pool_1`, `fdb_add_mac_pool_2`, `fdb_check_n_entries_by_dev_filter`, `nexthops_add`, and `multicast_fdb_entries_add`. Commands are namespace-scoped through `IP` and `BRIDGE`.

## Control flow
The main path parses options, checks root and iproute2/kernel support for VXLAN FDB flush, and runs each selected test with fresh `setup()`/`cleanup()`. Setup creates one namespace, two VXLAN devices, and two VLAN-filtering bridges. Each test populates FDB entries with distinct attributes, runs `bridge fdb flush ...`, and checks remaining entries with filtered `bridge fdb show` counts.

## Dependencies
Dependencies include root privileges, `ip`, `bridge`, namespace support, VXLAN support, bridge VLAN filtering, FDB nexthop support, and an iproute2 version that exposes `[no]router` flush arguments. Kernel support is probed by attempting `bridge fdb flush dev vx10`.

## Integration points
This is an iproute2/kernel integration test: it exercises user-facing `bridge fdb` syntax and validates VXLAN/bridge driver behavior. Nexthop object tests integrate with `ip nexthop ... fdb`.

## Risks
Entry counting uses `grep` over human-readable `bridge fdb show`, so output formatting changes can break tests. The local `log_test()` shadows counter variables with locals, which can interfere with aggregate accounting if not intended by the shell scoping behavior. Some tests intentionally expect partial failure, such as flushing VXLAN with a VLAN argument while still flushing bridge master entries.

## Test/build signals
Skip signals cover missing root, missing `ip`, old iproute2, or absent kernel VXLAN flush support. Individual checks print OK/FAIL, and selected tests run from a fresh topology to isolate FDB state.
