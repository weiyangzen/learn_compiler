# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/mlx5hws.h

## Purpose
`mlx5hws.h` is the public HWS API header for direct mlx5 hardware steering. It exposes context, table, matcher, rule, action, send-queue, debug, and BWC entry points plus enums and attribute structures used by flow-steering integration code.

## Important APIs/Data Structures
- Enums define table type, matcher resource mode, action types, action flags, ASO meter colors, send queue actions, flow source, insert/distribute modes, matcher size type, and flow operation status.
- Attribute structs include `mlx5hws_context_attr`, `mlx5hws_table_attr`, `mlx5hws_matcher_attr`, and `mlx5hws_rule_attr`.
- `struct mlx5hws_rule_action` carries per-rule action parameters for tag, counter offset, modify-header offset/data, reformat offset/header index/data, VLAN push header, and ASO meter offset/color.
- Action construction structs cover reformat headers, insert-header, remove-header, modify-header pattern, and destination array entries.
- Public functions cover context open/close/peer, table create/destroy/default miss, match/action templates, matcher create/destroy/attach/resize, rule create/destroy/action update, action creation/destruction, queue polling/action, debug dump, and BWC matcher/rule operations.
- `mlx5hws_is_supported()` checks required device capabilities.

## Control Flow
This header describes expected caller flow: open context, create tables, create match/action templates, create matchers, create actions, enqueue rule operations, drain or poll send queues, update/destroy rules, then tear down matchers/tables/context. BWC APIs provide blocking rule creation/update/destruction by wrapping the lower-level asynchronous HWS rule path.

## Dependencies
The API references mlx5 core device, flow table, HWS opaque objects, PRM-style match buffers, and queue completion arrays. It relies on device capabilities `wqe_based_flow_table_update_cap` and `ignore_flow_level_rtc_valid` for support detection.

## Integration Points
`fs_hws.c` uses this header as its main HWS interface: context/table/matcher/rule/action calls, BWC flow group/rule calls, and action constructors. `matcher.c`, `rule.c`, `pool.c`, and `pat_arg.c` implement or consume many of the declared APIs through internal headers.

## Risks
The API mixes asynchronous low-level rule operations with blocking BWC operations; callers must use the correct completion model. Offsets in `mlx5hws_rule_action` must be unique while data is mutable because changing data is not atomic. Hardware support is limited to FDB table type in this subset. Action order is not enforced by the type system and must match templates and hardware constraints.

## Test/Build Signals
Build tests should compile users with opaque type declarations and all prototypes. Runtime tests should cover support detection, context queue sizing, table miss chaining, matcher/rule lifecycle, action creation for all declared action types used by flow steering, send queue drain/poll behavior, and BWC rule create/update/destroy.
