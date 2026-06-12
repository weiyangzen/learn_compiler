# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/rule.h

## Purpose
`rule.h` declares the private HWS rule state machine, match tag storage, resize bookkeeping, and rule helper APIs used by matcher, send, and BWC code.

## Important APIs/Data Structures
- Size constants define STE control bytes, action bytes, normal match tag size, and jumbo tag size.
- `enum mlx5hws_rule_status` tracks create/update/delete/failure lifecycle.
- `enum mlx5hws_rule_move_state` tracks idle, writing, and deleting states during matcher resize.
- `struct mlx5hws_rule_match_tag` stores either a jumbo tag or a split action/match layout.
- `struct mlx5hws_rule_resize_info` stores old RTC IDs, rule index, move state, and saved STE WQE control/data segments.
- `struct mlx5hws_rule` stores matcher, tag or resize info, current/old action STE chunks, used RTC IDs, status, pending WQEs, and skip-delete.
- Declared APIs include rule skip, action STE free, resize add/remove/move-state helpers, and resize info cleanup.

## Control Flow
The header itself has no executable flow. The declared state machine is driven by `rule.c`: create moves from creating to created on completion, update uses updating/updated, delete uses deleting/deleted, failures use failing/failed, and resize uses the separate move state in `resize_info`.

## Dependencies
It references matcher, action STE chunks, WQE segment sizes, rule attributes, and send queues through the HWS internal include graph. It also depends on normal versus jumbo tag sizes used by definer/matcher code.

## Integration Points
`rule.c` implements these helpers. `matcher.c` calls move helpers during resize. Send/completion code uses `struct mlx5hws_rule` status and pending WQEs. BWC wrappers expose blocking rule behavior on top of this lower-level state.

## Risks
The union between `tag` and `resize_info` means callers must know whether a matcher is resizable before accessing rule state. Old action STE chunks must be freed only after replacement/deletion is safe. Status and move-state values are byte-sized and must remain synchronized with completion handling.

## Test/Build Signals
Build coverage should validate all users include the same rule layout. Runtime coverage should observe correct status transitions, normal and jumbo tag deletion, resize state allocation/clear, skip RX/TX decisions, and action STE release after delete/update.
