# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc.h

## Purpose
`bwc.h` declares the backward-compatible (BWC) HWS matcher and rule interface. It adapts legacy-style rule operations to the newer HWS matcher/rule machinery with dynamic matcher resizing and synchronous queue polling.

## Important APIs and Data Structures
- Constants define initial matcher size, resize step, rehash threshold, burst polling threshold, max attached action templates, max action count, and polling timeout.
- `enum mlx5hws_bwc_matcher_type` distinguishes simple matchers, first complex matchers, and complex submatchers.
- `struct mlx5hws_bwc_matcher_size` tracks log size, rule count, and rehash-needed state for RX and TX sides separately.
- `struct mlx5hws_bwc_matcher` wraps an HWS matcher, one match template, multiple action templates, optional complex matcher data, priority, RX/TX sizing state, and per-BWC-queue rule lists.
- `struct mlx5hws_bwc_rule` wraps an HWS rule, links to subrules for complex matches, stores queue/flow source/skip flags, and participates in per-queue lists.
- Public APIs create/destroy simple matchers, allocate/free BWC rules, create/destroy simple rules, fill rule attributes, and poll BWC queues.
- Inline helpers calculate the number of BWC queues and map a BWC queue index to a real send queue ID.

## Control Flow
BWC queues are derived from the context queue layout: aside from a control queue, half are regular HWS queues and half are BWC queues. A BWC rule gets assigned a BWC queue index, converted to a send queue ID, and inserted synchronously with polling. Matcher sizing grows when rule count crosses a threshold and can shrink when both RX and TX counts drop to zero.

## Dependencies
The header depends on HWS matcher, action template, rule, table, context, and complex BWC types. It uses atomics, list nodes, and context flags.

## Integration Points
The implementation in `bwc.c` uses these types for simple matcher/rule logic. `bwc_complex.c` embeds simple BWC matchers as submatchers. Context setup supplies BWC queue locks and send queues. Action update APIs operate on the last subrule for complex rules.

## Risks
- Queue mapping assumes the context queue layout described in the inline comment; changing queue allocation elsewhere would break BWC.
- `MLX5HWS_BWC_MAX_ACTS` bounds action type conversion; callers must terminate rule actions correctly.
- RX/TX rule counters and rehash flags are atomic, but matcher mutation is protected by queue locks, so lock ordering must remain consistent.

## Test/Build Signals
Build signals include matching declarations for implementation-defined functions. Runtime coverage should include simple matcher create/destroy, rule create/update/destroy, action template expansion past the initial dummy template, queue polling, resize, and shrink-to-initial-size behavior.
