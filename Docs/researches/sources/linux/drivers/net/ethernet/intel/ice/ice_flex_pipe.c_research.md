# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_flex_pipe.c

## Purpose

`ice_flex_pipe.c` is the core flexible-pipeline programming layer for the Intel ICE driver subset. It manages Dynamic Device Personalization package table state, packet-type groups, VSI groups, profile IDs, profile TCAM entries, extraction sequences, RSS/FD profile masks, tunnel boost TCAM updates, and the hardware update-package buffers needed to apply those changes.

The file sits below `ice_flow.c`: flow profiles are translated into flexible-pipe profiles by `ice_add_prof()`, then associated with hardware VSIs by `ice_add_prof_id_flow()` or removed by `ice_rem_prof_id_flow()`.

## Important APIs and Data Structures

Exported APIs include `ice_acquire_change_lock()`, `ice_release_change_lock()`, `ice_hw_ptype_ena()`, `ice_get_open_tunnel_port()`, `ice_udp_tunnel_set_port()`, `ice_udp_tunnel_unset_port()`, `ice_set_dvm_boost_entries()`, `ice_find_prot_off()`, `ice_fill_blk_tbls()`, `ice_init_hw_tbls()`, `ice_clear_hw_tbls()`, `ice_free_hw_tbls()`, `ice_add_prof()`, `ice_rem_prof()`, `ice_search_prof_id()`, `ice_add_prof_id_flow()`, `ice_rem_prof_id_flow()`, and `ice_flow_assoc_fdir_prof()`.

Key local structures are `ice_blk_size_details`, which encodes per-block table capacities and field-vector direction, `ice_fd_src_dst_pair`, which drives Flow Director source/destination swap handling, and change-list records `struct ice_chs_chg` from `ice_flex_type.h`.

The main persistent state is stored in `hw->blk[blk]`: `xlt1` maps PTYPEs to PTGs, `xlt2` maps VSIs to VSIGs, `prof` holds profile TCAM entries, `prof_redir` holds redirection entries, `es` holds extraction sequences/profile maps, `masks` holds per-PF mask registers, and `prof_id` tracks available software profile IDs.

## Control Flow

Initialization starts with `ice_init_hw_tbls()`, which allocates software mirrors for every block, initializes RSS/profile locks, sets block table sizes from `blk_sizes`, and allocates XLT1/XLT2/profile/ES arrays. `ice_fill_blk_tbls()` then copies package sections from `hw->seg` into those software mirrors using `ice_fill_tbl()` and reconstructs PTG/VSIG membership with `ice_init_sw_db()`.

Profile creation starts at `ice_add_prof()`. It reuses an existing extraction sequence if possible, otherwise allocates a hardware profile ID, optionally adjusts FD swap registers, configures profile masks, writes the extraction sequence, and adds an `ice_prof_map` mapping a profile cookie to one or more PTG/attribute pairs. Later, `ice_add_prof_id_flow()` attaches that profile to a VSI by finding or creating the right VSIG, creating TCAM entries, adjusting priority, building an update package, and calling `ice_update_pkg()`.

Profile removal is the inverse path: `ice_rem_prof()` finds the profile map, calls `ice_rem_flow_all()` to detach matching TCAM/VSIG state, decrements the extraction-sequence reference count, frees masks/profile IDs when unused, and drops the profile map.

Tunnel configuration flows through netdev UDP tunnel callbacks. `ice_udp_tunnel_set_port()` maps VXLAN/GENEVE stack indices into sparse device table entries, then `ice_create_tunnel()` patches boost TCAM key bytes for Rx and Tx parser sections. `ice_udp_tunnel_unset_port()` restores the original boost entries via `ice_destroy_tunnel()`.

## Dependencies

This file includes `ice_common.h`, `ice_flex_pipe.h`, `ice_flow.h`, and `ice.h`. It depends on Linux bitmap/list/mutex/devm allocation helpers, register accessors `rd32()`/`wr32()`, AdminQ resource helpers such as `ice_alloc_hw_res()` and `ice_free_hw_res()`, package helpers such as `ice_pkg_buf_alloc()`, `ice_pkg_buf_alloc_section()`, `ice_update_pkg()`, and package section enumerators. It also relies on definitions from `ice_flex_type.h`, `ice_ddp.h`, and hardware register macros.

## Integration Points

`ice_flow.c` calls `ice_add_prof()`, `ice_rem_prof()`, `ice_add_prof_id_flow()`, `ice_rem_prof_id_flow()`, `ice_flow_assoc_fdir_prof()`, and `ice_search_prof_id()` to materialize abstract flow/RSS profiles into hardware tables.

The network stack enters through `ice_udp_tunnel_set_port()` and `ice_udp_tunnel_unset_port()`, using `udp_tunnel_nic_set_port_priv()` to keep the stack's logical index bound to the device's sparse tunnel entry.

Reset and package-load paths are expected to call `ice_init_hw_tbls()`, `ice_fill_blk_tbls()`, `ice_clear_hw_tbls()`, and `ice_free_hw_tbls()` to keep software mirrors synchronized with package contents and hardware ownership.

## Risks

The file maintains several coupled software mirrors of hardware tables. A partial failure after software state changes but before `ice_update_pkg()` can leave rollback to callers or later cleanup paths.

VSIG and TCAM priority behavior depends on ordered linked lists. Adding a profile at the wrong list end changes matching priority.

Profile mask allocation is limited per PF and can fail late in profile creation. Flow Director also mutates extraction sequences to satisfy source/destination pairing, so callers must not assume the passed field vector remains untouched.

Tunnel table indexing is sparse. Wrong `idx` to device-entry conversion or stale `hw_priv` can program or clear the wrong boost entry.

Locking is split across `tnl_lock`, `prof_map_lock`, block flow profile locks, RSS locks, and mask locks. Callers need to respect established call paths to avoid stale state or lock inversions.

## Test and Build Signals

Build coverage should catch missing prototypes, register macro drift, and structure layout mismatches across `ice_flex_pipe.h`, `ice_flex_type.h`, and DDP package structures.

Runtime validation should exercise package load/reset, RSS profile add/remove, Flow Director profile add/remove with source/destination fields, VXLAN/GENEVE tunnel add/remove, DVM boost programming, and profile exhaustion paths.

Useful debug signals are negative errno returns from `ice_update_pkg()`, `ice_alloc_hw_res()`, `ice_add_prof_id_flow()`, and `ice_rem_prof_id_flow()`, plus ICE debug categories `ICE_DBG_PKG`, `ICE_DBG_FLOW`, and `ICE_DBG_INIT`.
