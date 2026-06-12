# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v1.c

## Purpose
`dr_ste_v1.c` implements the version 1 software-steering entry encoder for mlx5 direct rules. It translates high-level match fields and rule actions into hardware STE bytes, exposes v1-specific setters/getters, and registers a `struct mlx5dr_ste_ctx` used by the common steering pipeline. The file is also the shared base implementation for later steering formats: v2 reuses almost all v1 builders and action setters, while v3 overrides only the action layouts that changed.

## Important APIs and Data Structures
- `mlx5dr_ste_get_ctx_v1()` returns the v1 `mlx5dr_ste_ctx` function table.
- Low-level STE accessors include `dr_ste_v1_init()`, `dr_ste_v1_set_miss_addr()`, `dr_ste_v1_get_miss_addr()`, `dr_ste_v1_set_hit_addr()`, `dr_ste_v1_set_next_lu_type()`, `dr_ste_v1_prepare_for_postsend()`, and byte-mask helpers.
- Action encoders include `dr_ste_v1_set_actions_rx()`, `dr_ste_v1_set_actions_tx()`, `dr_ste_v1_set_encap()`, VLAN push/pop, decap, insert/remove header, modify-list, ASO flow meter, flow tag, and counter programming.
- Match-builder init functions populate `struct mlx5dr_ste_build` for L2, L3, L4, MPLS, GRE, Geneve, VXLAN-GPE, GTP-U, flex parser, metadata registers, ICMP, source GVMI/QPN, and range matching.
- The v1 modify-field table maps `MLX5_ACTION_IN_FIELD_*` software fields to v1 hardware field IDs, bit ranges, and L3/L4 type constraints.

## Control Flow
The common path initializes a `mlx5dr_ste_build` by calling one of the `dr_ste_v1_build_*_init()` functions. Each init function writes a bit mask from the mask match parameter, sets `sb->lu_type`, calculates `sb->byte_mask`, and assigns a tag-builder callback. Later, the tag callback copies concrete match values into the STE tag and clears consumed fields from `struct mlx5dr_match_param`.

Action control flow is direction-specific. `dr_ste_v1_set_actions_tx()` lays out TX actions in the supported order: pop VLAN, modify header, push VLAN, encap/insert/remove header, ASO, range, counter, and final hit address. `dr_ste_v1_set_actions_rx()` starts with decap, then tag, VLAN pop/push, modify header, encap variants, ASO, range, counter, and final hit address. Both functions allocate extra match STEs with `dr_ste_v1_arr_init_next_match()` when the current STE has insufficient action space or when action combinations require separation.

`dr_ste_v1_prepare_for_postsend()` swaps tag and mask areas for full-size STE posts, while range-match STEs are encoded so this common swap still results in valid hardware layout.

## Dependencies
This file includes `mlx5_ifc_dr_ste_v1.h` for hardware bitfield structures and `dr_ste_v1.h` for v1 constants/prototypes. It depends heavily on `dr_types.h` types through the header, including `mlx5dr_ste_ctx`, `mlx5dr_match_param`, `mlx5dr_ste_build`, `mlx5dr_action`, action attributes, command caps, domain peer lookup, pattern and argument managers, and ICM addresses. It uses kernel helpers and mlx5 bitfield macros such as `MLX5_SET`, `MLX5_GET`, `MLX5_ADDR_OF`, `ARRAY_SIZE`, `WARN_ON`, `memcpy`, and `memset`.

## Integration Points
The returned `ste_ctx_v1` is selected by the common direct-rule layer based on firmware steering format version. Matchers and rules consume the builder callbacks through `struct mlx5dr_ste_ctx`; action creation code consumes the modify-field table and action allocation hooks. Pattern/argument modify-header support integrates with `mlx5dr_ptrn_cache_get_pattern()`, `mlx5dr_arg_get_obj()`, and their put functions. Source GVMI/QPN matching integrates with vport capability lookup and peer domains.

## Risks
The file is layout-sensitive: field IDs, bit offsets, header anchors, action sizes, and byte-mask calculations must match hardware. Many tag builders intentionally zero consumed input fields, so callers must treat match parameters as mutable staging buffers. Action packing is constrained by STE action capacity; incorrect ordering can silently program unsupported combinations. The v1 code is reused by v2/v3, so changes here may affect multiple hardware formats.

## Test and Build Signals
Primary build signal is compiling `CONFIG_MLX5_SW_STEERING` with this file and the common steering modules. Runtime signals include successful creation of direct-rule matchers/rules that exercise L2/L3/L4 matches, tunnel flex parser matches, VLAN actions, encap/decap, modify header, ASO flow meter, range matching, and counter actions. Useful negative tests include invalid IP version values, invalid source vports, unsupported action combinations, insufficient decap L3 action buffer size, and pattern/argument allocation failures.
