# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc.c

## Purpose
`bwc.c` implements the simple backward-compatible HWS matcher/rule path. It provides synchronous rule create, destroy, update, matcher resize, action-template attachment, and queue completion polling on top of native HWS objects.

## Important APIs and Data Structures
- `mlx5hws_bwc_matcher_create()` allocates a BWC matcher, initializes RX/TX size state, and chooses simple or complex creation based on definer fit.
- `mlx5hws_bwc_matcher_create_simple()` creates rule-list arrays, an initial dummy action template, a match template, and an HWS matcher configured for hash insertion and resizable rule resources.
- `mlx5hws_bwc_rule_create()` allocates a BWC rule, derives skip flags from flow source, selects a random BWC queue, and dispatches to simple or complex creation.
- `mlx5hws_bwc_rule_create_simple()` gets or attaches a compatible action template, increments counters with possible resize, creates the HWS rule synchronously, and rehashes/retries on collision-like failures.
- `mlx5hws_bwc_rule_destroy_simple()` synchronously destroys the HWS rule, removes it from the list, decrements counters, and may shrink an empty matcher.
- `mlx5hws_bwc_rule_action_update()` updates the last subrule when operating on a complex rule chain.
- `mlx5hws_bwc_queue_poll()` polls completions with timeout, validates operation status, and optionally drains.

## Control Flow
Matcher creation sets `MLX5HWS_MATCHER_RESOURCE_MODE_RULE`, hash insert/distribute mode, resizable resources, and a fixed max number of action-template attachments. Rule creation holds the selected BWC queue lock, attaches or reuses an action template, updates RX/TX counters, possibly releases the single queue lock to take all BWC queue locks for resize, then queues and drains the HWS rule operation.

Resize creates a new HWS matcher with updated sizes, sets it as the resize target, moves all rules, then swaps `bwc_matcher->matcher` to the new matcher and destroys the old matcher. Errors during movement are reported but the resize target is still completed because the old matcher cannot remain in resize state.

Destroy mirrors create: it holds the queue lock, queues deletion, drains completion, removes list state, decrements counters, and if the matcher is empty releases the queue lock to take all locks and shrink the matcher.

## Dependencies
The file depends on context BWC support, send queues, matcher create/destroy/resize APIs, rule create/destroy/update APIs, action template APIs, complex BWC helpers, atomic counters, mutexes, lists, and random queue selection.

## Integration Points
It is the main external BWC API used by callers that want old-style synchronous semantics. Complex BWC delegates individual subrule operations back to these simple functions. Context queue locks serialize operations and prevent resize races. Definer fitting decides whether the matcher can remain simple.

## Risks
- Lock ordering is delicate: single queue locks are dropped before taking all queue locks for resize/shrink/action-template extension, then reacquired.
- Rehash cannot be rolled back if rule movement partly fails; the code intentionally completes removal of the old matcher.
- Rule counters are incremented before insertion and must be decremented on every failure path.
- The action-template array grows with `krealloc`; failures must leave size accounting consistent.
- Queue polling timeout is long and synchronous, so stalled firmware completions can block BWC callers for up to `MLX5HWS_BWC_POLLING_TIMEOUT`.

## Test/Build Signals
Signals include BWC context unsupported rejection, successful simple matcher lifecycle, rule insert/delete/update, queue-full and timeout error handling, action-template expansion, automatic resize at threshold, retry after collision, shrink when empty, and complex matcher delegation preserving update on the last subrule.
