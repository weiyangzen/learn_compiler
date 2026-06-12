# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_dbg.c

## Purpose
`dr_dbg.c` implements debugfs dump support for SWS FDB domains. It tracks tables and rules in debug lists, serializes domain/table/matcher/rule/action state into CSV-like records, buffers the dump across large memory chunks, and exposes it through a seq_file debugfs entry.

## Important APIs and Data Structures
- Public list hooks are `mlx5dr_dbg_tbl_add()`, `mlx5dr_dbg_tbl_del()`, `mlx5dr_dbg_rule_add()`, and `mlx5dr_dbg_rule_del()`.
- Public lifecycle APIs are `mlx5dr_dbg_init_dump()` and `mlx5dr_dbg_uninit_dump()`.
- Dump record types are enumerated by `enum dr_dump_rec_type`.
- Dump buffering uses `struct mlx5dr_dbg_dump_data` and `struct mlx5dr_dbg_dump_buff` from `dr_dbg.h`.
- The seq_file implementation is `dr_dump_start()`, `dr_dump_next()`, `dr_dump_stop()`, and `dr_dump_show()`.

## Control Flow
FDB domain initialization creates `steering/fdb` debugfs directories, a per-domain dump file, initializes the debug table list, and creates the dump mutex. Table/rule add/delete hooks maintain lists under `dbg_mutex`. When a dump starts, an atomic state prevents concurrent dumps, buffers are allocated, the domain and debug mutexes are taken, and the code walks domain info, send ring, tables, matchers, rules, STE memory, and actions into fixed-size strings. seq_file iteration then returns each buffer until EOF, where buffers are freed and state returns to free.

## Dependencies
- Includes Linux debugfs, seq_file, hex, kernel, and version headers plus `dr_types.h`.
- Calls DR helpers for STE hardware bytes, ICM addresses, reverse rule traversal, argument object IDs, and domain locking.
- Depends on action, matcher, table, rule, send-ring, vport-cap, and domain structures.

## Integration Points
- `dr_domain.c` initializes/uninitializes dumping as part of domain lifecycle.
- Table and rule modules must call the add/delete hooks for dump visibility.
- Userspace debug tooling can parse the numeric record types and payload fields emitted here.

## Risks
- Dump output depends on internal structure layout and action enum coverage; new action types need dump support to remain observable.
- The dump buffer can grow to many 64 MiB chunks for large steering databases.
- Concurrent dump attempts return `-EBUSY`; tooling should retry rather than assuming dump failure is fatal.
- Debugfs init is intentionally unsupported for NIC RX/TX domains and logs a warning.

## Test and Build Signals
- Build should catch format string and struct field drift.
- Runtime tests should create FDB domains with tables, matchers, rules, and diverse actions, then read debugfs and validate record presence/order.
- Concurrency tests should attempt simultaneous dump reads and list mutations under domain locks.
