# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/matcher.h

## Purpose
`matcher.h` declares the private matcher model used by HWS rule insertion. It defines sizing policy constants, matcher flags, match-template storage, RTC/STE identifiers, IP-version tracking, and inline predicates for matcher behavior.

## Important APIs/Data Structures
- Assured collision constants (`MLX5HWS_MATCHER_ASSURED_*`) encode table depth and row-ratio policy for large hash matchers.
- `enum mlx5hws_matcher_flags` marks collision, resizable, and isolated matchers.
- `struct mlx5hws_match_template` binds a definer, field-copy array, raw match mask, and match criteria.
- `struct mlx5hws_matcher_match_ste` stores RX/TX RTC IDs and STE base IDs.
- `struct mlx5hws_matcher` holds table pointer, attributes, template arrays, action STE count, flags, IP-version state, end FT ID, collision/resize pointers, match STE resources, and table-list node.
- Inline helpers classify jumbo templates, resizable/in-resize/isolated matchers, and insert-by-index mode.

## Control Flow
The header itself only has inline predicates. Runtime control flow is implemented in `matcher.c`, where these fields govern resource allocation, flow-table chaining, collision fallback, and resize operations.

## Dependencies
It references `struct mlx5hws_definer`, `struct mlx5hws_definer_fc`, `struct mlx5hws_action_template`, `struct mlx5hws_table`, `struct mlx5hws_matcher_attr`, list heads, and definer jumbo detection.

## Integration Points
`matcher.c` owns initialization and teardown. `rule.c` reads matcher attributes, flags, RTC IDs, collision matcher IDs, action templates, and IP-version state while creating/deleting/updating rules. `mlx5hws.h` exposes the public matcher API whose internal state is described here.

## Risks
Bitfield IP-version tracking is mutable as rules are added, so inconsistent rule values can poison a matcher for later inserts. The flags are stored in `u8`; new flags must not overflow. Template and action arrays are copied into the matcher and must remain consistent with collision matcher clones.

## Test/Build Signals
Tests should show inline predicates agree with matcher attributes/flags, jumbo match templates select jumbo tag handling, insert-by-index direct-index paths work, and resizable matcher state blocks new source inserts during resize.
