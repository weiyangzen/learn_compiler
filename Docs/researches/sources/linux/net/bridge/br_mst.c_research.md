# Research: sources/linux/net/bridge/br_mst.c

## Purpose
`br_mst.c` implements bridge Multiple Spanning Tree (MST) support. It tracks whether MST mode is enabled, maps VLANs to MST instances, stores per-port per-MSTI state through VLAN state, exposes get/fill/process netlink helpers, and pushes MST state/mapping to switchdev.

## Important APIs and Data Structures
- Mode control: `br_mst_enabled()`, `br_mst_set_enabled()`, and `br_mst_uninit()`.
- Query APIs: `br_mst_get_info()` returns VLANs in an MSTI; `br_mst_get_state()` returns a port's state for an MSTI.
- State/mapping APIs: `br_mst_set_state()`, `br_mst_vlan_set_msti()`, and `br_mst_vlan_init_state()`.
- Netlink helpers: `br_mst_info_size()`, `br_mst_fill_info()`, and `br_mst_process()`.
- `DEFINE_STATIC_KEY_FALSE(br_mst_used)` provides a global static key for MST-enabled fast paths elsewhere.

## Control Flow
- `br_mst_set_enabled()` refuses mode changes while any bridge port has VLANs configured, pushes `SWITCHDEV_ATTR_ID_BRIDGE_MST`, updates the static key, and toggles `BROPT_MST_ENABLED`.
- New VLANs start in MSTI 0 via `br_mst_vlan_init_state()`. Master VLANs start forwarding; port VLANs inherit the port STP state.
- `br_mst_vlan_set_msti()` pushes the VLAN-to-MSTI mapping to switchdev, updates the bridge VLAN's `msti`, then synchronizes each port VLAN state with an existing VLAN in the same MSTI or disables it if it is the first VLAN in that MSTI on the port.
- `br_mst_set_state()` optionally pushes per-port MST state to switchdev for nonzero MSTIs, then updates all port VLANs whose bridge VLAN maps to that MSTI.
- `br_mst_process()` parses nested `IFLA_BRIDGE_MST_ENTRY` attributes and applies each requested MSTI state to a port.

## Dependencies
- Depends on bridge VLAN groups and VLAN state helpers, bridge option bits, static branches, switchdev attributes, netlink attribute policies, RTNL for query/mode operations, and RCU for per-port VLAN state updates.
- Integrates with ingress/egress state checks through `br_mst_is_enabled()` and VLAN state used by other bridge paths.

## Integration Points
- `br_input.c` defers STP filtering when MST is enabled so VLAN/MST state can decide ingress behavior.
- `br_forward.c` allows egress delivery when MST is enabled and relies on VLAN egress logic for per-MST state.
- `br_if.c` calls `br_mst_uninit()` during bridge deletion.
- Bridge netlink and VLAN configuration paths call the fill/process and VLAN-MSTI helpers.
- Switchdev drivers receive bridge MST enablement, VLAN MSTI mapping, and port MST state.

## Risks
- MST mode cannot be toggled after VLANs exist; callers must sequence MST enablement before VLAN creation.
- MSTI 0 is reserved for CST and is not sent as a port MST switchdev state in `br_mst_set_state()`.
- Per-port state is stored on VLAN objects, so a missing VLAN membership yields `-ENOENT` for state queries and no state update for that port.
- The `seen` bitmap in fill/size helpers suppresses duplicate MSTI entries, so the chosen state is the first VLAN encountered for each MSTI.

## Test and Build Signals
- Test enabling/disabling MST before VLAN creation, rejection after VLANs exist, VLAN-to-MSTI assignment, per-port MSTI state changes, and netlink dump/process paths.
- Verify switchdev attribute behavior for supported and `-EOPNOTSUPP` drivers.
- Runtime forwarding tests should cover different VLANs mapped to different MSTIs with distinct port states.
