# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_filters.h

## Purpose
Declares the Atlantic RX filter API used by ethtool, VLAN netdev operations, and device open/feature paths.

## Important APIs/Data Structures
`enum aq_rx_filter_type` distinguishes VLAN, ethertype, and L3/L4 filter types. `struct aq_rx_filter` stores an `hlist_node`, cached `ethtool_rx_flow_spec`, and resolved type. Public functions manage the hardware filter state, add/delete/get/list RX NFC rules, delete VLAN filters by VLAN ID, clear and reapply all rules, update active VLAN filters, and turn VLAN offload off.

## Control Flow
No executable code. The declared API supports add/delete/list flows from `aq_ethtool.c` and lifecycle flows from `aq_main.c`.

## Dependencies
Includes `aq_nic.h`, so the API is coupled to the core Atlantic NIC state. It uses Linux ethtool flow-spec types and hardware filter state embedded in `aq_nic_s`.

## Integration Points
`aq_ethtool_ops` uses this header for RX NFC operations. Netdev VLAN callbacks use `aq_del_fvlan_by_vlan` and `aq_filters_vlans_update`. Device open uses `aq_reapply_rxnfc_all_rules`; feature disabling uses `aq_clear_rxnfc_all_rules` and `aq_filters_vlan_offload_off`.

## Risks
Because filter rules are cached in software and replayed to hardware, callers must keep list state synchronized with hardware programming results. API functions return negative errno values that must be propagated to userspace to avoid false success.

## Test/Build Signals
Compilation validates function signatures. Runtime validation comes from ethtool RX classification commands, VLAN add/remove operations, and successful rule reapplication after interface restart.
