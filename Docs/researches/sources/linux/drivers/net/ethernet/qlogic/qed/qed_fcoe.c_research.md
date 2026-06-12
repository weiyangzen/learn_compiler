# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_fcoe.c

## Purpose
`qed_fcoe.c` implements the QED core-side FCoE offload interface. It allocates and initializes FCoE protocol state, starts and stops the FCoE function in firmware, manages offloaded connection objects and their CIDs, posts FCoE slowpath ramrods, exposes FCoE device information and callbacks through `struct qed_fcoe_ops`, and gathers firmware FCoE statistics for management consumers.

## Important APIs/Data Structures
- Internal connection state: `struct qed_fcoe_conn` stores list linkage, CID/FW CID, queue DMA addresses, terminate-parameter DMA address, MAC address fields, FC payload/timer settings, VLAN, FC source/destination IDs, flags, and default queue index.
- Per-hwfn FCoE manager state comes from `struct qed_fcoe_info` in `qed_fcoe.h`, containing a spinlock and free connection list.
- Firmware ramrod helpers: `qed_sp_fcoe_func_start`, `qed_sp_fcoe_func_stop`, `qed_sp_fcoe_conn_offload`, and `qed_sp_fcoe_conn_destroy`.
- Resource lifecycle APIs: `qed_fcoe_alloc`, `qed_fcoe_setup`, and `qed_fcoe_free`.
- Exported module API: `qed_get_fcoe_ops` returns `qed_fcoe_ops_pass`; `qed_put_fcoe_ops` is an exported no-op.
- Client-facing ops in `qed_fcoe_ops_pass` include `fill_dev_info`, `start`, `stop`, `register_ops`, `acquire_conn`, `release_conn`, `offload_conn`, `destroy_conn`, and `get_stats`.
- `struct qed_hash_fcoe_con` wraps active connections for `cdev->connections` hash lookup by handle/ICID.

## Control Flow
- `qed_fcoe_alloc` allocates `p_hwfn->p_fcoe_info` and initializes the free-list head; `qed_fcoe_setup` initializes the lock and clears/configures every FCoE task context according to `num_tasks`.
- `qed_fcoe_start` posts the function-start ramrod, marks `QED_FLAG_STORAGE_STARTED`, initializes the connection hash, and optionally fills task-memory layout into `struct qed_fcoe_tid`.
- `qed_sp_fcoe_func_start` validates requested CQs, acquires a dummy FCoE CID, clears its context, writes PF queue/task/BDQ parameters into the ramrod, and posts `FCOE_RAMROD_CMD_ID_INIT_FUNC`.
- Connection acquisition allocates a hash wrapper, acquires an FCoE CID, obtains or allocates a `qed_fcoe_conn`, computes `fw_cid`, inserts the connection in the hash table, and returns the handle, FW CID, and optional doorbell address.
- `qed_fcoe_offload_conn` looks up the handle, copies client-supplied queue addresses, timers, MACs, FC IDs, VLAN, and flags into `qed_fcoe_conn`, then posts the offload ramrod.
- `qed_fcoe_destroy_conn` posts a terminate ramrod using client-provided terminate parameters. `qed_fcoe_release_conn` removes the hash entry, releases the CID, and returns the connection to the free list.
- `qed_fcoe_stop` refuses to stop while active connections remain, posts the function-stop ramrod, clears task enablement in hardware, and clears `QED_FLAG_STORAGE_STARTED`.
- Statistics flow acquires a PTT, reads Tstorm RX and Pstorm TX FCoE stats from storm memory, converts counters, and optionally augments MCP stats with protocol callback login failures.

## Dependencies
- Includes Linux DMA, PCI, interrupt, workqueue, list, spinlock, and basic kernel headers.
- Depends on QED context, device API, FCoE header, HSI, hardware access, interrupts, IRO offsets, LL2, MCP, register, slowpath, and SR-IOV headers.
- Uses public FCoE client definitions from `<linux/qed/qed_fcoe_if.h>`.
- Calls shared device functions from `qed_dev.c`, including PTT acquisition, PQ lookup, context CID/task helpers, and common device info fill.
- Relies on firmware HSI ramrod structs and storm statistics layouts for exact field packing and endian conversions.

## Integration Points
- `qed_dev.c` calls `qed_fcoe_alloc`, `qed_fcoe_setup`, and `qed_fcoe_free` when the hardware personality is `QED_PCI_FCOE`.
- External FCoE clients obtain `qed_fcoe_ops_pass` through `qed_get_fcoe_ops` and drive start, connection, offload, destroy, stats, and callback registration flows.
- `qed_fill_fcoe_dev_info` bridges core device discovery to FCoE clients by returning common device info, BDQ producer addresses, WWPN/WWNN, and CQ count.
- `qed_get_protocol_stats_fcoe` integrates FCoE firmware counters and optional upper-layer login-failure callbacks into MCP protocol statistics.
- LL2 and common ops are included in the FCoE ops table through `qed_common_ops_pass` and `qed_ll2_ops_pass`.

## Risks
- Connection objects own several coherent DMA allocations. Allocation failure unwinds multiple PBL/page arrays, and any missing free can leak DMA memory.
- `qed_fcoe_stop` requires an empty connection hash; leaked or unreleased handles prevent clean storage shutdown.
- The connection hash is keyed by ICID and guarded indirectly by the storage-started flag; misuse before start or after stop returns lookup failures.
- `qed_fcoe_release_connection` puts connection objects on a free list after CID release. Stale users of a handle or connection pointer can race with reuse by a later acquire.
- Ramrod population depends on firmware layout, endian conversions, and feature/resource counts. Wrong BDQ, CQ, or queue offsets can break offload in firmware.
- Statistics require a PTT and direct storm-memory reads; atomic callers must pass the correct `is_atomic` hint.

## Test/Build Signals
- Build with `CONFIG_QED_FCOE=y` or `m` to compile this implementation and with FCoE disabled to verify the inline stubs in `qed_fcoe.h`.
- Start/stop tests should verify duplicate starts are harmless, stopping with active connections fails, and stopping after all releases succeeds.
- Connection lifecycle tests should acquire, offload, destroy, release, and reacquire connections while checking CID reuse, doorbell address validity, and hash cleanup.
- Fault injection around coherent DMA allocation should validate all partial allocation paths free previously allocated queue pages and PBLs.
- Firmware integration tests should confirm function-start, offload, terminate, and stop ramrods complete and that FCoE RX/TX statistics increase under traffic.
