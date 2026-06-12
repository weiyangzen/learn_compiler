# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_table.c

## Purpose
`dr_table.c` manages direct-rule software-owned flow tables. It allocates per-direction anchor hash tables, creates the firmware flow-table object that points at those anchors, maintains table miss actions, exposes table IDs, and destroys table resources.

## Important APIs and Data Structures
- `mlx5dr_table_create()` allocates `struct mlx5dr_table`, initializes RX/TX steering anchors according to domain type, creates the software-owned flow table through firmware command helpers, and registers debug tracking.
- `mlx5dr_table_destroy()` tears down the firmware table, anchor hash tables, miss-action reference, domain reference, and debug node.
- `mlx5dr_table_set_miss_action()` updates RX and/or TX miss paths to either a destination table action or the domain default ICM address.
- `mlx5dr_table_get_id()` returns the firmware table ID.
- `mlx5dr_table_get_from_fs_ft()` bridges from `struct mlx5_flow_table` to its direct-rule table.
- Internal data structures are `struct mlx5dr_table`, `struct mlx5dr_table_rx_tx`, `struct mlx5dr_ste_htbl`, `struct mlx5dr_htbl_connect_info`, and destination-table actions.

## Control Flow
Table creation increments the domain refcount, allocates a table object, sets level/flags/refcount, and calls `dr_table_init()`. Initialization branches by domain type: NIC RX initializes only RX, NIC TX initializes only TX, and FDB initializes both. Each direction allocates a single-entry anchor hash table, initializes it with a miss connection to the NIC domain default ICM address, posts it to hardware, and takes a hash-table reference. After anchors exist, `dr_table_create_sw_owned_tbl()` sends the firmware flow-table create command with RX/TX ICM addresses and tunnel reformat flags.

Miss-action updates lock the domain, patch the last matcher end anchor or the start anchor when no matcher exists, and then update action refcounts. Destruction refuses busy tables, removes debug tracking, destroys the firmware table, releases anchors, drops miss-action and domain references, and frees the object.

## Dependencies
The file includes `dr_types.h`, which supplies all direct-rule object definitions, locking helpers, ICM pool helpers, command wrappers, debug hooks, and flow-table constants. It calls functions implemented in other steering files such as `mlx5dr_ste_htbl_alloc()`, `mlx5dr_ste_htbl_init_and_postsend()`, `mlx5dr_ste_htbl_free()`, `mlx5dr_htbl_get()/put()`, `mlx5dr_cmd_create_flow_table()`, and `mlx5dr_cmd_destroy_flow_table()`.

## Integration Points
`fs_dr.c` creates and destroys these tables for the flow-steering core. Matchers attach to `tbl->matcher_list` and per-NIC matcher lists, and miss-action updates reconnect the tail of those chains. Firmware command integration creates a real mlx5 flow table whose root ICM address is the software-steering anchor.

## Risks
Miss-action updates are order-sensitive and must patch both RX and TX sides for FDB domains. Reference counts protect domains, tables, hash tables, and actions; missed increments or decrements can cause leaks or use-after-free. Creating the firmware table depends on anchor ICM addresses already being valid. Destroying a table with active matchers or rules is rejected only by table refcount, so upstream ownership must maintain references correctly.

## Test and Build Signals
Build signal is successful compilation with the direct-rule command, ICM, STE, matcher, and debug modules. Runtime signals include creating/destroying NIC RX, NIC TX, and FDB tables, setting and clearing miss actions to another table, chaining tables through flow steering, and verifying busy-table destruction returns `-EBUSY`. Error-path tests should force anchor allocation or firmware table creation failure and confirm resources unwind.
