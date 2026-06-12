# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_filters.c

## Purpose
Implements Atlantic RX filtering for ethtool RX NFC rules and VLAN offload state. It validates user flow rules, maintains an ordered software filter list, translates rules into hardware filter data, and reapplies or clears filters during device lifecycle changes.

## Important APIs/Data Structures
Public functions include `aq_get_hw_rx_fltrs`, `aq_add_rxnfc_rule`, `aq_del_rxnfc_rule`, `aq_get_rxnfc_rule`, `aq_get_rxnfc_all_rules`, `aq_clear_rxnfc_all_rules`, `aq_reapply_rxnfc_all_rules`, `aq_filters_vlans_update`, `aq_filters_vlan_offload_off`, and `aq_del_fvlan_by_vlan`. Internal logic uses `struct aq_rx_filter`, `struct aq_hw_rx_fltrs_s`, L2 ethertype filters, VLAN filters, and L3/L4 filters.

## Control Flow
Add-rule flow validates location/type/action, checks feature support and duplicates, allocates `aq_rx_filter`, inserts it by location, and programs hardware. Delete flow finds by location, clears hardware, removes list node, and frees memory. L2, VLAN, and L3/L4 rules are routed to specialized translation functions. VLAN update rebuilds the hardware VLAN table from active VLAN bits plus queue-assigned VLAN filters, then toggles VLAN control based on filter capacity and promiscuous mode.

## Dependencies
Depends on ethtool flow-spec structures, VLAN helpers, hlist APIs, netdev feature bits, Atlantic hardware location constants, `aq_hw_ops` filter callbacks, and `aq_nic_s` state.

## Integration Points
Called from `aq_ethtool.c` RX NFC callbacks, `aq_main.c` VLAN add/remove and feature changes, and `aq_ndev_open` to reapply saved rules after initialization.

## Risks
IPv4 and IPv6 L3/L4 filters cannot be mixed; location constraints are hardware-specific. Software list updates happen before hardware programming in places, requiring error cleanup. VLAN table capacity can force promiscuous VLAN behavior. Queue validation depends on RSS queues and traffic classes.

## Test/Build Signals
Test with `ethtool -N/-n` for ethertype, VLAN VID, VLAN priority, IPv4/IPv6 TCP/UDP/SCTP, discard actions, duplicate detection, invalid locations, VLAN offload toggles, and reopen/reapply behavior.
