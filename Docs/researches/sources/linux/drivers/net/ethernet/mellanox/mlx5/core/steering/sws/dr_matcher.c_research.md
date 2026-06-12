# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_matcher.c

## Purpose
`dr_matcher.c` creates, initializes, connects, disconnects, and destroys software steering matchers for mlx5 Direct Rules. A matcher translates a user-supplied match mask into an ordered chain of STE builders, allocates the start and end anchor hash tables for RX/TX NIC paths, and splices the matcher into a priority-ordered table list.

## Important APIs/Data Structures
- Public entry points are `mlx5dr_matcher_create()`, `mlx5dr_matcher_destroy()`, `mlx5dr_matcher_add_to_tbl_nic()`, `mlx5dr_matcher_remove_from_tbl_nic()`, and `mlx5dr_matcher_select_builders()`.
- `struct mlx5dr_matcher` owns the parsed mask, priority, refcount, debug rule list, and per-direction `rx`/`tx` matchers.
- `struct mlx5dr_matcher_rx_tx` holds `ste_builder_arr`, `num_of_builders_arr`, active `ste_builder`, `s_htbl`, `e_anchor`, priority, rule count, and table list node.
- The file uses many `dr_mask_is_*()` helpers and `DR_MASK_IS_*` macros to classify fields across outer/inner L2, IPv4/IPv6, L4, MPLS, GRE, VXLAN-GPE, Geneve, GTP-U, ICMP, metadata registers, flex parser fields, and tunnel headers.

## Control Flow
Creation increments the table refcount, allocates the matcher, copies and validates the mask with `dr_matcher_copy_param()`, and initializes NIC resources according to domain type. NIC initialization builds all IPv4/IPv6 outer/inner builder combinations, allocates a one-entry end anchor, and allocates the start table using the first selected builder's lookup type and byte mask.

Builder selection copies the matcher's mask into a temporary `mlx5dr_match_param`, runs `mlx5dr_ste_build_pre_check()`, and appends builders in protocol order. As each builder consumes mask fields, the final byte scan verifies no unsupported mask bytes remain. FDB RX can suppress source-port matching because that pipe is already connected to wire traffic.

When rules are inserted, `mlx5dr_matcher_add_to_tbl_nic()` places the NIC matcher into the parent table list by priority. `dr_nic_matcher_connect()` programs the end anchor to hit the next matcher or miss to the table default, programs the start table to miss to the end anchor, and updates the previous anchor to hit this matcher. Removal reverses the splice by connecting the previous anchor to the next matcher or default miss target.

## Dependencies
The file depends on `dr_types.h`, domain/table locks, ICM-backed STE hash table allocation, `mlx5dr_ste_*` builder wrappers, hardware capability fields in `mlx5dr_cmd_caps`, flex parser IDs, debug logging/list support, and Direct Rules domain types `NIC_RX`, `NIC_TX`, and `FDB`.

## Integration Points
Rule creation uses `mlx5dr_matcher_select_builders()` to select the active builder chain for actual packet values. Rule insertion/removal calls matcher table connect/disconnect APIs as the first rule appears or last rule disappears. `dr_ste.c` supplies mask parsing, pre-checks, and builder wrapper APIs; format-specific files such as `dr_ste_v0.c` implement the builder functions behind `dmn->ste_ctx`.

## Risks
Mask consumption is the main correctness guard: a missed field can either reject valid masks as unsupported or silently build a too-broad matcher if the consuming builder clears the wrong byte. Capability-gated tunnel fields must match firmware support, especially flex parser allocation for VXLAN-GPE, Geneve, GTP-U, MPLS-over-GRE/UDP, and ICMP. Priority list insertion and removal must preserve anchor connectivity or traffic can bypass, duplicate, or terminate at the wrong matcher. FDB RX/TX skip and source-port optimization depend on domain direction semantics.

## Test/Build Signals
Build signals include successful compilation of the mlx5 steering objects with all builder declarations available. Runtime coverage should create empty, IPv4, IPv6, inner/outer, metadata, flex parser, and tunnel matchers; verify unsupported partial masks return `-EINVAL` or `-EOPNOTSUPP`; add and remove multiple priorities in RX, TX, and FDB tables; and confirm matcher destruction returns `-EBUSY` while rules still hold references.
