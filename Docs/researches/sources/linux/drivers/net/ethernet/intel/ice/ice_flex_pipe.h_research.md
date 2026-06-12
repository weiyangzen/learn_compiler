# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_flex_pipe.h

## Purpose

`ice_flex_pipe.h` declares the public interface for flexible-pipeline package, profile, PTYPE, tunnel, and hardware table management. It exposes the services implemented by `ice_flex_pipe.c` and related package code to flow, RSS, Flow Director, reset, and tunnel-management paths.

## Important APIs and Data Structures

The header includes `ice_type.h` and defines `ICE_FDIR_REG_SET_SIZE` for Flow Director register grouping.

Locking and package APIs include `ice_acquire_change_lock()`, `ice_release_change_lock()`, `ice_aq_upload_section()`, `ice_init_pkg()`, `ice_copy_and_init_pkg()`, `ice_is_init_pkg_successful()`, `ice_pkg_buf_alloc_single_section()`, `ice_pkg_buf()`, and `ice_pkg_buf_free()`. In the listed source subset, several package-init and package-buffer helper declarations are not implemented in `ice_flex_pipe.c`, so they are external contracts visible through this header.

Flexible-pipe profile APIs include `ice_add_prof()`, `ice_rem_prof()`, `ice_search_prof_id()`, `ice_add_prof_id_flow()`, `ice_rem_prof_id_flow()`, `ice_flow_assoc_fdir_prof()`, `ice_find_prot_off()`, `ice_get_sw_fv_bitmap()`, `ice_init_prof_result_bm()`, and `ice_get_sw_fv_list()`.

Tunnel and table lifecycle APIs include `ice_get_open_tunnel_port()`, `ice_udp_tunnel_set_port()`, `ice_udp_tunnel_unset_port()`, `ice_set_dvm_boost_entries()`, `ice_hw_ptype_ena()`, `ice_init_hw_tbls()`, `ice_fill_blk_tbls()`, `ice_clear_hw_tbls()`, `ice_free_hw_tbls()`, and `ice_free_seg()`.

## Control Flow

Consumers initialize hardware table mirrors with `ice_init_hw_tbls()`, load package-derived table data with `ice_fill_blk_tbls()`, and clear or free state during reset/unload with `ice_clear_hw_tbls()` and `ice_free_hw_tbls()`.

Flow/RSS code constructs a profile with `ice_add_prof()`, associates it to VSIs with `ice_add_prof_id_flow()` or `ice_flow_assoc_fdir_prof()`, and removes the association/profile with `ice_rem_prof_id_flow()` and `ice_rem_prof()`.

Tunnel callbacks use `ice_udp_tunnel_set_port()` and `ice_udp_tunnel_unset_port()` as netdev-facing entry points while lower-level code can query currently programmed ports with `ice_get_open_tunnel_port()`.

## Dependencies

The declarations depend on core ICE types from `ice_type.h`, including `struct ice_hw`, `enum ice_block`, `enum ice_prof_type`, `struct ice_prot_lkup_ext`, `struct ice_fv_word`, `struct ice_buf_hdr`, and `enum ice_ddp_state`. The tunnel APIs also depend on Linux netdev and UDP tunnel types.

## Integration Points

`ice_flow.h` and `ice_flow.c` depend on profile and association APIs from this header to turn flow segment definitions into hardware state.

DDP package-loading code uses the package initialization/upload declarations. Reset and device teardown code use the hardware table lifecycle calls. Netdev UDP tunnel infrastructure uses the UDP tunnel callbacks.

## Risks

The header exposes APIs with mixed ownership rules: some functions allocate devm-backed state, some expect caller-held locks, and some mutate hardware via AdminQ package updates. The comments in the implementation are needed to understand those contracts.

Functions declared here but not implemented in the listed `.c` file create a cross-file dependency not visible in this subset. Changes to these prototypes require checking the broader package implementation when full-project research is allowed.

`ice_add_prof()` takes many parallel inputs, including PTYPE bitmaps, attributes, extraction sequence words, masks, RSS symmetry, and Flow Director swap policy. Incorrect parameter combinations can create profiles that build but match unexpected traffic.

## Test and Build Signals

Compilation should validate that the prototypes remain consistent with call sites in `ice_flow.c` and any package-loading code.

Functional tests should cover DDP package initialization, hardware table allocation/free, RSS/FD profile add/remove, VSI association changes, and UDP tunnel add/remove callbacks.

Warnings around unused or mismatched declarations are useful signals because this header is a public boundary for multiple ICE subsystems.
