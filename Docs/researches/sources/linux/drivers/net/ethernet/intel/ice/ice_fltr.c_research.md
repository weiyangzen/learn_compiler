# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_fltr.c

## Purpose

`ice_fltr.c` is a convenience wrapper around the ICE switch/filter engine. It builds `struct ice_fltr_info` list entries for common VSI filter operations, delegates list programming to lower-level switch APIs, logs promiscuous-mode errors, and provides single-filter helpers for MAC, broadcast MAC, VLAN, and ethertype rules.

## Important APIs and Data Structures

Exported APIs include `ice_fltr_free_list()`, `ice_fltr_set_vlan_vsi_promisc()`, `ice_fltr_clear_vlan_vsi_promisc()`, `ice_fltr_clear_vsi_promisc()`, `ice_fltr_set_vsi_promisc()`, `ice_fltr_add_mac_to_list()`, `ice_fltr_add_mac_list()`, `ice_fltr_remove_mac_list()`, `ice_fltr_remove_all()`, `ice_fltr_add_mac()`, `ice_fltr_add_mac_and_broadcast()`, `ice_fltr_remove_mac()`, `ice_fltr_add_vlan()`, `ice_fltr_remove_vlan()`, `ice_fltr_add_eth()`, and `ice_fltr_remove_eth()`.

The central data structure is `struct ice_fltr_info`, populated with lookup type, filter action, VSI handle, source ID, direction flag, and lookup-specific data. The list node type is `struct ice_fltr_list_entry`.

Local helper paths are `ice_fltr_add_entry_to_list()`, `ice_fltr_add_vlan_to_list()`, `ice_fltr_add_eth_to_list()`, and preparation functions that build a temporary list, invoke a lower-level add/remove callback, and free the temporary list.

## Control Flow

For a single MAC, VLAN, or ethertype operation, the public helper creates a temporary list, populates one or two `ice_fltr_info` entries, calls the matching lower-level list operation, and frees the list. `ice_fltr_add_mac_and_broadcast()` adds both the requested MAC and the broadcast address to one temporary list.

For already prepared filter lists, `ice_fltr_add_mac_list()` and `ice_fltr_remove_mac_list()` directly call `ice_add_mac()` and `ice_remove_mac()`.

Promiscuous mode helpers call `ice_set_vlan_vsi_promisc()`, `ice_clear_vsi_promisc()`, or `ice_set_vsi_promisc()` and log errors unless the lower layer reports `-EEXIST`.

`ice_fltr_remove_all()` removes all filters for a VSI and unsynchronizes netdev unicast and multicast address lists if a netdev is attached.

## Dependencies

This file includes `ice.h` and `ice_fltr.h`. It depends on switch/filter APIs such as `ice_add_mac()`, `ice_remove_mac()`, `ice_add_vlan()`, `ice_remove_vlan()`, `ice_add_eth_mac()`, `ice_remove_eth_mac()`, `ice_remove_vsi_fltr()`, `ice_set_vlan_vsi_promisc()`, `ice_clear_vsi_promisc()`, and `ice_set_vsi_promisc()`.

It also uses Linux device-managed allocation, list helpers, Ethernet address helpers, and netdev address synchronization helpers.

## Integration Points

VSI setup and teardown paths use these helpers to add/remove MAC, broadcast, VLAN, ethertype, and promiscuous filters without manually constructing `ice_fltr_info`.

The lower-level switch filter engine owns actual hardware programming. This file only builds the list format and chooses lookup/action/source fields.

Netdev integration appears in `ice_fltr_remove_all()`, which clears synchronized unicast and multicast filter state after removing VSI filters.

## Risks

Temporary list entries use `devm_kzalloc()` and are freed with `devm_kfree()`. Any lower-level API must consume the list synchronously; retaining list pointers after the call would be unsafe.

Allocation uses `GFP_ATOMIC`, suggesting some callers may be in contexts where sleeping allocations are not allowed. Expanding the wrapper with blocking operations could break those paths.

MAC filters are always marked `ICE_FLTR_TX` with `ICE_SRC_ID_VSI`; ethertype filters choose `ICE_SRC_ID_VSI` for Tx and `ICE_SRC_ID_LPORT` otherwise. Incorrect direction/source pairing changes match semantics.

Promiscuous helpers suppress `-EEXIST` logs, so callers must interpret that return if duplicate state matters.

## Test and Build Signals

Build coverage should catch changes to `struct ice_fltr_info`, lookup type enums, and switch API prototypes.

Runtime validation should cover adding/removing a single MAC, MAC plus broadcast, VLAN with TPID validity, Rx/Tx ethertype filters, VSI promiscuous set/clear for VLAN and non-VLAN cases, and full VSI filter removal.

Memory-leak or use-after-free checks should focus on temporary filter list lifetime around lower-level switch API calls.
