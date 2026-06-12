# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_rule.c

## Purpose
`dr_rule.c` creates and destroys mlx5 software steering rules inside a matcher. It validates rule values against the matcher mask, builds the hardware STE chain, handles hash-table insertion, collision lists, table growth and rehashing, action STE chaining, FDB RX/TX split behavior, and cleanup of rule/action references.

## Important APIs/Data Structures
- Public entry points are `mlx5dr_rule_create()`, `mlx5dr_rule_destroy()`, `mlx5dr_rule_set_last_member()`, and `mlx5dr_rule_get_reverse_rule_members()`.
- `struct mlx5dr_rule` owns the matcher pointer, flow source, per-direction `rx`/`tx` rule members, debug node, and action-member list.
- `struct mlx5dr_rule_rx_tx` tracks the owning NIC matcher and the last STE in that direction's rule chain.
- `struct mlx5dr_ste_send_info` objects batch hardware writes for newly created, updated, or rehashed STEs.
- Collision handling uses per-bucket `miss_list` chains, one-entry collision hash tables, `ste_chain_location`, `next_htbl`, and hash-table control counters.

## Control Flow
Creation increments the matcher refcount, verifies the value buffer size and value-within-mask constraints, allocates the rule, refcounts actions, and dispatches by domain type. FDB creation copies the match parameter because building the first direction consumes fields; RX and TX insertion can be skipped based on source port and flow source.

NIC insertion locks the NIC domain, selects builders based on actual outer and inner IP version, connects the matcher to the table if this is the first rule, builds an array of STE bytes, lets the action layer add action data or extra action STEs, and walks each builder-generated STE through the current hash table. Empty buckets allocate new branches and next hash tables. Existing buckets either reuse a matching nonterminal STE, report duplicate final entries, grow the table if collision thresholds allow, or append a collision entry to the miss list. Hardware updates are sent in reverse order after successful construction.

Rehashing allocates a larger hash table, formats it, copies every miss-list entry into the new table, posts the new table, updates previous pointers, and queues the previous-table STE update. Destruction walks from the last STE back to the first, drops references through `mlx5dr_ste_put()`, disconnects an idle matcher from its table, removes action references, deletes debug state, and frees the rule.

## Dependencies
The file depends on matcher builder selection, STE construction and hash-table APIs from `dr_ste.c`, action STE construction from the action layer, ICM pool sizing, send-info pooling and post-send APIs from `dr_send.c`, domain/table locks, mlx5 flow-source constants, kernel list/refcount helpers, and debug rule hooks.

## Integration Points
`dr_matcher.c` supplies matcher lifecycle and table connectivity. `dr_ste.c` owns STE memory semantics, next-table creation, hash index calculation, and removal behavior. `dr_send.c` posts queued hardware updates. Action objects are refcounted here and encoded through `mlx5dr_actions_build_ste_arr()`. FDB rules integrate with RX/TX steering domains and source-port routing decisions.

## Risks
Collision and rehash paths are high risk because software list state, table refcounts, hardware miss addresses, and rule last-member pointers must remain consistent. Partial construction failures must clean queued `ste_send_info` objects and already referenced STEs without disconnecting matchers that still have rules. Reverse hardware update ordering is required so dependent STEs exist before predecessors point at them. Duplicate final STEs are detected but still flow through collision handling, so callers rely on correct error and debug semantics. Stack-optimized STE arrays are disabled under small `CONFIG_FRAME_WARN` values, which can hide allocation-path bugs if only one build mode is tested.

## Test/Build Signals
Build signals include successful compilation with action, matcher, STE, send, and ICM helpers. Runtime tests should insert and delete rules in NIC RX, NIC TX, and FDB domains; cover source-port and flow-source skip cases; validate value-not-in-mask rejection; force collisions and duplicate final entries; trigger hash growth and rehash; build rules requiring extra action STEs; inject allocation/post-send failures; and verify matcher refcounts and action refcounts return to baseline after destruction.
