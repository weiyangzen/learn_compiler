# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/debug.c

## Purpose
`debug.c` implements debugfs dumping for HWS state. It emits a CSV-like hierarchy of context, capabilities, send engines, STC pools, tables, matchers, templates, definers, and action STE tables.

## Important APIs and Data Structures
- `hws_debug_dump_context_info()` emits context identity, support flag, PCI name, format version, kernel version, attributes, and capabilities.
- `hws_debug_dump_context_send_engine()` emits per-queue send engine and send ring details.
- `hws_debug_dump_context_stc()` emits STC pool base IDs for local and mirror resources.
- `hws_debug_dump_table()` emits table IDs, types, levels, ICM roots, default miss pointer, and nested matchers.
- `hws_debug_dump_matcher()` emits matcher identity, match STE RTC/base IDs, end FT ICM roots, attributes, match templates, definers, and action templates.
- `hws_debug_dump_action_ste_pool()` walks available action STE tables under the pool lock and emits RTC/STE base IDs.
- `mlx5hws_debug_init_dump()` creates `steering/fdb/ctx_%p`; `mlx5hws_debug_uninit_dump()` removes the steering debugfs tree.

## Control Flow
A debugfs read calls `hws_dump_show()`, which calls `hws_debug_dump()` with the file-private context. The dump takes `ctx->ctrl_lock`, emits context data, queues, STC resources, all tables and nested matchers, and all action STE pools. Table and matcher dumping query firmware flow table ICM addresses through command helpers.

## Dependencies
The file depends on debugfs, seq_file, kernel version macros, HWS internal structures, command flow table query, action type string conversion, definer selector fields, pool base helpers, context lists, and action STE pool locks.

## Integration Points
Context lifecycle registers and unregisters the debugfs tree. Debug output introspects objects created by context, table, matcher, action, definer, BWC, and action STE pool code. External tooling can parse rows using resource type IDs from `debug.h`.

## Risks
- Dumping holds `ctx->ctrl_lock` while performing firmware flow table queries, so slow commands can block control operations.
- Action STE dumping currently walks only `available` lists, not `full` lists, so debug visibility may omit fully allocated tables.
- Pointer-derived IDs are not globally unique.
- Any change to row order or field count can break out-of-tree parsers.

## Test/Build Signals
Signals include successful debugfs read during active HWS use, valid rows for contexts/tables/matchers/action STE tables, command query failures propagating cleanly from the read, and no deadlock with concurrent action STE allocation or context teardown.
