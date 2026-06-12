# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_fdb_local_vlan_0.sh

## Purpose

`bridge_fdb_local_vlan_0.sh` tests the bridge `fdb_local_vlan_0` behavior, which shares local FDB entries through VLAN 0. It validates local MAC FDB presence, end-to-end forwarding to bridge or port MAC addresses, runtime toggling, MAC address changes, and behavior for nonexistent or misleading VLAN-0 FDB entries.

## Important APIs and Data Structures

- `ALL_TESTS` runs no-sharing and sharing variants for 802.1d and 802.1q modes plus `test_addr_set`.
- MAC constants `pMAC`, `bMAC`, `mMAC`, and `xMAC` are used for port, bridge, misleading, and nonexistent FDB scenarios.
- Topology helpers include `host_create()`, `h3_create()`, `switch_create()`, `setup_prepare()`, `adf_bridge_configure()`, and `adf_bridge_create()`.
- Verification helpers are `check_fdb_local_vlan_0_support()`, `check_mac_presence()`, `do_sharing_test()`, `do_end_to_end_test()`, `do_tests()`, `nonexistent_fdb_test()`, and `misleading_fdb_test()`.
- Deferred cleanup uses `defer`, `defer_scope_push`, `defer_scope_pop`, and `in_defer_scope` from the forwarding library.

## Control Flow

Setup assigns six netdevs to two bridged hosts, a routed third host, and three switch ports. It prepares VRFs, enables forwarding, installs host routes, adds tc ingress counters on `h2` and `h3`, and brings up switch links. Test variants create bridge `br` with VLAN filtering enabled or disabled and with `fdb_local_vlan_0` initially enabled or disabled. They then validate FDB entries on VLAN 0 versus VLANs 1 through 3, send UDP traffic with mausezahn to selected destination MACs, read tc counter deltas, change MAC addresses, and toggle `fdb_local_vlan_0`.

## Dependencies

The script depends on forwarding `lib.sh`, ADF wrapper helpers, `ip`, `bridge`, `jq`, `tc flower`, mausezahn via `$MZ`, VRF/forwarding helpers, bridge VLAN filtering, and kernel/iproute2 support for `fdb_local_vlan_0`.

## Integration Points

It targets Linux bridge FDB local-entry sharing semantics and the bridge VLAN lookup path. It also integrates with routing between bridged and routed segments, tc ingress counters for packet observation, and forwarding selftest deferred cleanup facilities.

## Risks

The test is sensitive to bridge JSON FDB representation of VLAN 0 as `null`. End-to-end checks assume exact packet counter deltas of 10, which can be affected by background traffic or delayed counter updates. Runtime MAC changes and toggles rely on deferred cleanup to restore state. Feature probing is wrapped in defer scopes; if support is absent, selected sharing assertions are skipped rather than executed.

## Test and Build Signals

Passing signals include correct VLAN-0-only local FDB entries when sharing is enabled, expected per-VLAN local entries when sharing is disabled, exact tc counter increments for bridge and port MAC traffic, flooding behavior for nonexistent FDB entries, and correct behavior after MAC changes and toggles. Unsupported `fdb_local_vlan_0` produces a logged skip for FDB sharing.
