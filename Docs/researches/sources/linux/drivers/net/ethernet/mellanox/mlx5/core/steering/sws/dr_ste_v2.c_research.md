# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v2.c

## Purpose
`dr_ste_v2.c` registers the software-steering context for steering format v2. It is intentionally small: v2 keeps the v1 STE layout/build behavior for most operations, but uses the v2 modify-header field mapping from `dr_ste_v2.h` and slightly different action capability flags.

## Important APIs and Data Structures
- `mlx5dr_ste_get_ctx_v2()` returns the file-local `ste_ctx_v2`.
- `ste_ctx_v2` is a `struct mlx5dr_ste_ctx` filled mostly with `dr_ste_v1_*` builder callbacks, setters/getters, action encoders, modify-header allocation hooks, and postsend preparation.
- `modify_field_arr` points to `dr_ste_v2_action_modify_field_arr`.
- `actions_caps` includes TX pop, RX push, and RX encap capabilities, but not the v1 `DR_STE_CTX_ACTION_CAP_POP_MDFY` capability.

## Control Flow
There is no complex algorithm in this file. Common steering version selection calls `mlx5dr_ste_get_ctx_v2()`, then uses the returned function table. Every match-builder callback routes to the v1 implementation. RX/TX action packing routes to `dr_ste_v1_set_actions_rx()` and `dr_ste_v1_set_actions_tx()`, which inspect the v2 capability mask and v2 modify-field table when encoding the rule.

## Dependencies
The file includes `dr_ste_v1.h` for v1 implementations and shared constants, plus `dr_ste_v2.h` for the v2 modify-field table. It depends on `struct mlx5dr_ste_ctx` and action-cap flags through the included v1 header chain.

## Integration Points
This file integrates with the common context selector, likely `mlx5dr_ste_get_ctx(version)` in the broader steering code. Rule building, matcher building, and modify-header action creation treat the returned context as the active hardware-format backend. It also integrates with `dr_ste_v1.c` because nearly every function pointer targets v1 code.

## Risks
The main risk is accidental drift between v2 hardware semantics and reused v1 functions. The v2-specific modify-field array must be kept in sync with firmware field encodings; using v1 field IDs for v2 metadata registers would program wrong modify-header actions. Capability flags are also behaviorally important because the reused v1 action-packing code branches on them to decide when to split actions across STEs.

## Test and Build Signals
Compilation should catch missing v1 prototypes and missing v2 modify-field definitions. Runtime validation should cover modify-header actions for metadata registers, L2/L3/L4 fields, VLAN pop plus modify-header combinations, RX push/encap, TX pop, and ordinary match builders. A useful signal is that the same rule suite passes on v1 and v2 hardware except where capability differences intentionally change packing.
