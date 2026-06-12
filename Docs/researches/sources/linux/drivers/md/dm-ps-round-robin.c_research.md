# Research: sources/linux/drivers/md/dm-ps-round-robin.c

## Purpose
`dm-ps-round-robin.c` implements the basic `round-robin` multipath path selector. It cycles through valid paths in list order and moves each selected path to the tail, providing simple fair distribution among available paths.

## Important APIs/Data Structures
- `struct selector` contains valid and invalid path lists plus a spinlock.
- `struct path_info` stores the list node, `dm_path`, and repeat count.
- `rr_create()`/`rr_destroy()` allocate and free selector state.
- `rr_add_path()` parses an optional repeat count and adds the path to the valid list.
- `rr_select_path()` returns the first valid path and rotates it to the tail.
- `rr_fail_path()` and `rr_reinstate_path()` move paths between valid and invalid lists.

## Control Flow
The selector starts with empty lists. Each added path gets a `path_info` stored in `path->pscontext`. Failure removes a path from service by moving it to `invalid_paths`; reinstatement moves it back to the valid list. Selection under lock checks for an available path, rotates the selected entry, and returns `NULL` if the valid list is empty.

## Dependencies
It depends on Linux device-mapper, the path selector API, spinlocks, lists, slab allocation, and module registration.

## Integration Points
The multipath target registers and uses this selector by name `round-robin`. Table status emits the per-path repeat count. Info status emits no per-path metric because this selector has no dynamic load model.

## Risks
The selector ignores `nr_bytes` and path performance; it only balances by selection count. Repeat counts greater than one are deprecated and coerced to one, which simplifies behavior but can change old tuning. It relies on path failure notifications to avoid bad paths; absent notifications, it will continue to select them.

## Test/Build Signals
Signals include successful module build/registration, table parsing with zero or one repeat-count argument, deterministic path rotation, no selection when all paths fail, and correct table status output.
