# Research: sources/linux/drivers/ras/amd/atl/denormalize.c

## Purpose
`denormalize.c` reconstructs the interleave/coherent-station portions of an AMD system physical address from a normalized address. It handles power-of-two, non-power-of-two, DF3 6-channel, DF4, DF4.5, and MI300 address layouts before dehashing and base/hole adjustment complete translation.

## Important APIs/Data Structures
- Entry point `denormalize_address(struct addr_ctx *ctx)`.
- Common helpers derive destination fabric ID, make address gaps, calculate coherent-station IDs, insert ID bits, and map physical-to-logical coherent-station IDs.
- Non-power-of-two helpers: `denorm_addr_df3_6chan()`, `denorm_addr_df4_np2()`, and `denorm_addr_df4p5_np2()`.
- DF4.5 search state lives in `struct df4p5_denorm_ctx`.
- MI300 fixed mapping uses `phy_to_log_coh_st_map_mi300[]`.

## Control Flow
- `denormalize_address()` dispatches by `ctx->map.intlv_mode`: `NONE` is a no-op, DF4 NP2 modes use arithmetic reconstruction, DF4.5 NP2 modes search permutations, DF3 6-channel uses its dedicated algorithm, and remaining modes use `denorm_addr_common()`.
- Common denormalization converts physical coherent-station fabric ID to logical form, creates gaps in `ctx->ret_addr`, calculates the interleave ID for the selected mode, and inserts it into the correct bit positions.
- DF3 6-channel mode uses map size metadata to reconstruct most-significant interleave bits and adjust mod3 cases.
- DF4 NP2 mode reconstructs high bits using mod3 or mod5 groups, group offsets, socket-interleave considerations, and inline hash-bit calculation for bits 8, 12, and 13 as needed.
- DF4.5 NP2 mode initializes permutation context, iterates all lost-bit and dropped-remainder permutations, recalculates hash bits, validates candidate logical fabric ID and normalized address, and selects the highest matching SPA.

## Dependencies
- `internal.h` for address context, interleave modes, bit helpers, global `df_cfg`, and debug helpers.
- Register field macros for DF2/3/4/4.5 destination fabric IDs, remap enable, socket/die/component masks, and hash controls.
- `add_base_and_hole()` and `remove_base_and_hole()` from `core.c` for DF4.5 candidate validation.

## Integration Points
- Called by `norm_to_sys_addr()` before `dehash_address()`.
- Supplies mode-specific assumptions that `dehash.c` respects, including modes where hash bits are handled during denormalization.
- Uses address-map remap arrays populated by map/system discovery and global fabric masks in `df_cfg`.

## Risks
- DF4.5 NP2 reconstruction is search-based; incorrect permutation bounds, base bits, or validation can fail to find an address or choose the wrong candidate.
- `get_logical_coh_st_fabric_id()` debug prints the wrong value when remap lookup fails because it logs `log_fabric_id` after it reaches the sentinel.
- Many helpers return all-ones sentinel values for invalid modes; callers must treat those as invalid where applicable.
- MI300 mapping assumes fixed hardware physical-to-logical station ordering.
- Arithmetic relies on valid map metadata such as channel counts, interleave bit position, remap arrays, and node/socket/die masks.

## Test/Build Signals
- Compile coverage comes through `CONFIG_AMD_ATL`.
- Debug output traces DF4.5 permutation setup and candidate validation.
- Tests should cover every dispatch case, remap enabled/disabled, socket/die interleaving, MI300, and invalid interleave modes.
