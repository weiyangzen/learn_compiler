# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_fltr.h

## Purpose

`ice_fltr.h` declares the VSI filter helper API implemented by `ice_fltr.c`. It gives higher-level ICE code a compact interface for MAC, broadcast, VLAN, ethertype, promiscuous-mode, and full-VSI filter operations.

## Important APIs and Data Structures

The header includes `ice_vlan.h` so callers can pass `struct ice_vlan` to VLAN helpers.

List lifecycle and MAC APIs are `ice_fltr_free_list()`, `ice_fltr_add_mac_to_list()`, `ice_fltr_add_mac()`, `ice_fltr_add_mac_and_broadcast()`, `ice_fltr_add_mac_list()`, `ice_fltr_remove_mac()`, and `ice_fltr_remove_mac_list()`.

Promiscuous-mode APIs are `ice_fltr_set_vlan_vsi_promisc()`, `ice_fltr_clear_vlan_vsi_promisc()`, `ice_fltr_clear_vsi_promisc()`, and `ice_fltr_set_vsi_promisc()`.

VLAN and ethertype APIs are `ice_fltr_add_vlan()`, `ice_fltr_remove_vlan()`, `ice_fltr_add_eth()`, and `ice_fltr_remove_eth()`.

Cleanup and mutation APIs are `ice_fltr_remove_all()` and `ice_fltr_update_flags()`. In the listed source subset, `ice_fltr_update_flags()` is declared here but not implemented in `ice_fltr.c`, so it is an external contract outside this file pair.

## Control Flow

Callers either build a list with `ice_fltr_add_mac_to_list()` and submit it through a list API, or use single-filter helpers that allocate a temporary list internally.

Promiscuous calls operate directly on hardware/VSI identifiers and return lower-level status codes after optional error logging in the implementation.

Full cleanup calls `ice_fltr_remove_all()` for a VSI, which removes hardware filters and clears netdev synchronized address lists when present.

## Dependencies

The prototypes depend on `struct ice_hw`, `struct ice_vsi`, `struct ice_vlan`, `enum ice_sw_fwd_act_type`, Linux `struct device`, `struct list_head`, and fixed-width integer types.

The implementation depends on lower-level switch filter APIs from ICE core code, but callers of this header do not need to construct `struct ice_fltr_info` directly for common operations.

## Integration Points

VSI initialization, MAC address updates, VLAN membership changes, promiscuous-mode changes, ethertype filtering, and VSI teardown are expected consumers.

`ice_fltr.c` is the primary implementation for this header. `ice_fltr_update_flags()` must be resolved elsewhere when researching beyond the listed files.

## Risks

The header exposes both list-based and single-filter APIs. Callers must free lists they build with `ice_fltr_free_list()` after lower-level programming completes.

The action parameter is forwarded to switch rules, so using the wrong `enum ice_sw_fwd_act_type` can redirect, drop, or forward traffic incorrectly.

The declared but nonlocal `ice_fltr_update_flags()` can create link-time or behavioral surprises if its implementation diverges from the wrapper conventions in `ice_fltr.c`.

## Test and Build Signals

Compilation should validate prototype consistency with `ice_fltr.c` and consumers.

Functional tests should exercise MAC, broadcast MAC, VLAN, ethertype, promiscuous, flag-update, and remove-all paths for a VSI.

When changing this header, build both direct wrapper callers and the lower-level switch filter implementation because enum and structure contracts cross subsystem boundaries.
