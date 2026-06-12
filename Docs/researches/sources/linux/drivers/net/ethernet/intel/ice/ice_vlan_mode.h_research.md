# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vlan_mode.h

## Purpose
`ice_vlan_mode.h` exposes the minimal public VLAN mode interface for the ice driver. It lets callers query cached DVM state, request VLAN mode setup, and run post-package-download mode configuration without depending on the implementation details in `ice_vlan_mode.c`.

## Important APIs/Data Structures
The header forward-declares `struct ice_hw` and declares `ice_is_dvm_ena`, `ice_set_vlan_mode`, and `ice_post_pkg_dwnld_vlan_mode_cfg`.

## Control Flow
There is no runtime control flow in the header. The declared functions are called during device/package initialization and later from VLAN operation selection paths.

## Dependencies
This header intentionally has only a forward declaration dependency on `struct ice_hw`. The implementation depends on AQ commands, package metadata, recipe updates, and DVM protocol changes.

## Integration Points
`ice_vsi_vlan_ops.c`, `ice_vf_vsi_vlan_ops.c`, and `ice_vsi_vlan_lib.c` use `ice_is_dvm_ena` to pick SVM or DVM behavior. Initialization code calls `ice_set_vlan_mode` and `ice_post_pkg_dwnld_vlan_mode_cfg` around DDP download and global config sequencing.

## Risks
The include guard closing comment is missing a trailing underscore in the comment only; the actual guard macro is correct. More importantly, callers must understand that `ice_is_dvm_ena` returns cached state and is not an AQ query.

## Test/Build Signals
Build signals are straightforward header inclusion across VLAN users. Runtime validation should ensure that cached DVM state changes only through initialization/post-download configuration and drives the correct VLAN op table selection.
