# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v3.c

## Purpose
`dr_ste_v3.c` registers the software-steering context for steering format v3. Like v2, it reuses v1 match builders and most action packing logic, but overrides several action encoders whose hardware bitfield layouts changed in v3.

## Important APIs and Data Structures
- `mlx5dr_ste_get_ctx_v3()` returns `ste_ctx_v3`.
- v3-specific action functions include encap, push VLAN, pop VLAN, L3 encap, RX decap, insert header, remove header, and decap-L3 action-list construction.
- `ste_ctx_v3` uses the v2 modify-field array, v1 match builders, v1 generic RX/TX action packing, v1 STE accessors, and v1 modify-header pattern/argument allocation.
- The v3 action functions encode into `*_v3` hardware bitfield structures from `mlx5_ifc_dr.h`, while still using v1 action IDs and anchors.

## Control Flow
Common version selection calls `mlx5dr_ste_get_ctx_v3()`. Rule building then enters v1 action-packing functions through `set_actions_rx` or `set_actions_tx`; when those functions need to encode layout-sensitive actions, they dispatch through the context's v3 overrides. The v3 decap-L3 list builder validates action buffer capacity, writes a remove-header action, emits inline insert actions in reverse order for the replacement L2 header, and appends a small remove-by-size action to drop the extra padded bytes.

## Dependencies
The file includes `dr_ste_v1.h` and `dr_ste_v2.h`. It depends on v1 constants for action IDs, anchors, action sizes, helper setters such as `dr_ste_v1_set_reparse()`, and most builder/action infrastructure. It depends on v2 for `dr_ste_v2_action_modify_field_arr`. It uses v3 hardware field structs declared in `mlx5_ifc_dr.h`, which reaches this file through the included type chain.

## Integration Points
`ste_ctx_v3` integrates with the same common steering backend selection as v1 and v2. It provides a compatibility layer: most code sees a `struct mlx5dr_ste_ctx`, while this file swaps only the format-specific action encoders. Packet reformat actions created by fs_dr and dr_action eventually use these callbacks when rules are materialized.

## Risks
The v3 override boundary is narrow but sensitive. If a layout changed and this file still points to a v1 callback, hardware can receive malformed actions. Header insertion and decap-L3 logic depend on word-sized offsets, reverse-order inline inserts, and fixed padding removal. The file also inherits risks from v1 action packing because v1 decides how much space each action consumes before calling the v3 callbacks.

## Test and Build Signals
Compilation validates that v3 bitfield structs are available and that the context table matches `struct mlx5dr_ste_ctx`. Runtime tests should focus on v3 packet reformat actions: L2-to-tunnel encap, L2-to-L3-tunnel encap, tunnel decap, VLAN push/pop, arbitrary insert/remove header, and decap-L3 replacement headers of 14 and 18 bytes. Tests should also verify modify-header actions still use the v2 mapping on v3 hardware.
