# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/rule.c

## Purpose
`rule.c` implements HWS rule create, destroy, action update, and resize move operations. It builds STE WQEs from match/action templates, manages dependent WQEs and action STE chunks, stores delete/resize state, validates IP-version consistency, and updates rule status/completions through send queues.

## Important APIs/Data Structures
- Public APIs implemented are `mlx5hws_rule_create()`, `mlx5hws_rule_destroy()`, `mlx5hws_rule_action_update()`, `mlx5hws_rule_move_hws_add()`, `mlx5hws_rule_move_hws_remove()`, `mlx5hws_rule_move_in_progress()`, `mlx5hws_rule_skip()`, `mlx5hws_rule_free_action_ste()`, and `mlx5hws_rule_clear_resize_info()`.
- `struct mlx5hws_rule` stores matcher pointer, match tag or resize info, current and old action STE chunks, used RTC IDs, status, pending WQEs, and skip-delete flag.
- `struct mlx5hws_rule_resize_info` stores old RTCs, direct index, move state, and saved ctrl/data WQE segments.
- WQE construction uses `struct mlx5hws_send_ste_attr`, dependent WQE rings, action setters, and definer-created tags.

## Control Flow
Create first checks outer/inner IP-version consistency between the rule and matcher, validates queue/user data and resize state, initializes rule status, reserves a dependent WQE, optionally allocates action STE chunks, applies action setters from last STE to match STE, creates the match tag for non-index hash mode, sends or queues WQEs, saves delete/resize information, increments the queue rule count, and drains dependent WQEs unless bursting.

Destroy validates queue capacity, handles in-progress or failed rules, optionally synthesizes completion for skip-delete, drains dependencies, marks the rule deleting, loads the saved tag or resize tag, sends a deactivate STE WQE, and clears delete info. Update reuses the create path with `match_param == NULL`, saves old action STE state, copies the existing tag, and writes new action STEs/match STE. Resize move saves old RTCs and WQE segments, writes the same STE data to the destination matcher RTCs, then later removes the old STE through `mlx5hws_rule_move_hws_remove()`.

## Dependencies
The file depends on matcher internals, definer tag creation, action setter application, action STE pool allocation, send engine WQE posting/abort/drain/flush/completion helpers, Ethernet protocol constants, flow source constants, and HWS context/table state.

## Integration Points
`matcher.c` calls resize move APIs and supplies matcher RTC/action-template state. BWC rule code likely wraps these lower-level asynchronous operations for `fs_hws.c`. Action code supplies processed setters and action STE counts. Send queue completion code updates rule lifecycle externally after posted WQEs complete.

## Risks
Rule operations are asynchronous; callers must respect statuses and queue completions. `hws_rule_enqueue_precheck_update()` only allows updates for resizable, rule-index-optimized, or insert-by-index matchers. IP-version state is stored on the matcher and can reject later inconsistent rules. Action STE freeing is only safe after match STE deletion or replacement. Resize state uses saved WQE bytes; corruption or premature clear breaks moves/deletes. Direct-index mode requires correct `rule_idx`.

## Test/Build Signals
Tests should cover create/destroy/update for hash and index matchers, burst and non-burst queue paths, FDB flow-source skip RX/TX behavior, action STE allocation/free, failed queue handling, skip-delete rules, resize add/remove flows, IP-version conflict rejection, and completion status transitions.
