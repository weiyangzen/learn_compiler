# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/matcher.c

## Purpose
`matcher.c` implements HWS matcher lifecycle: attribute validation, definer binding, action-template processing, STE/RTC allocation, flow-table chaining, collision matcher creation, action-template attachment, match-template allocation, and resize setup.

## Important APIs/Data Structures
- Public APIs implemented here include `mlx5hws_matcher_create()`, `mlx5hws_matcher_destroy()`, `mlx5hws_match_template_create()`, `mlx5hws_match_template_destroy()`, `mlx5hws_matcher_attach_at()`, `mlx5hws_matcher_resize_set_target()`, `mlx5hws_matcher_resize_rule_move()`, and isolated end-FT update.
- `struct mlx5hws_matcher` state from `matcher.h` tracks table, attrs, copied templates, action STE count, flags, IP-version match hints, end FT, collision matcher, resize target, and match STE resources.
- Helper flows build collision matchers for large hash tables using assured-row ratio/depth constants.

## Control Flow
Matcher creation allocates a matcher, processes attributes, copies match/action templates, then under `ctx->ctrl_lock` binds match templates to definers, processes action templates, creates an end flow table, creates RX/TX RTCs, connects the matcher into the table priority chain, and optionally creates a collision matcher. On failure it unwinds in reverse order.

Connection flow differs for isolated and normal tables. Normal matchers are inserted by priority and link previous flow table miss to this matcher's RTCs, while this matcher's end FT points to the next matcher or default miss table. Isolated matchers maintain a local chain whose end points at a complex matcher's end FT. Destruction disconnects the chain, destroys RTCs/end FT, unbinds STE ranges and definers, and frees templates.

Resize setup validates table type, resizable flags, insert mode, current resize state, match-template equivalence, and action STE capacity before setting `src_matcher->resize_dst`. Rule moves delegate to `mlx5hws_rule_move_hws_add()`.

## Dependencies
The file depends on `internal.h` for HWS context/table/action/definer/cmd helpers. It calls firmware command wrappers for STE and RTC objects, table helpers for default FT and miss chaining, definer helpers for match layout and comparison, action helpers for template validation/processing, and rule move helpers for resizing.

## Integration Points
`fs_hws.c` reaches this path indirectly through BWC matcher creation. `rule.c` uses matcher RTC IDs, collision matcher RTCs, action templates, match templates, action STE counts, insert modes, and resize state. Table code owns the matcher list and miss-table relationships.

## Risks
Matcher connection/disconnection is order-sensitive; failed FT/RTC updates can leave fatal topology errors. Collision matcher sizing assumes the 3% assured ratio policy. Attribute validation must match firmware capabilities for hash split, linear lookup, STE allocation granularity, and RTC depth. `mlx5hws_matcher_attach_at()` grows arrays after creation, so collision matcher template-array synchronization must remain correct. Resize comparison relies on definer equivalence and action STE capacity; missed incompatibilities can corrupt moved rules.

## Test/Build Signals
Coverage should include matcher create/destroy for hash and index modes, rule-count and htable sizing, collision matcher creation, isolated and non-isolated flow-table chains, flow-source optimization, invalid capability combinations, action-template attachment beyond initial capacity, and resize target/move prechecks. Build signals include successful compilation with all command/table/definer/action helpers.
