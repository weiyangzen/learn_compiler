# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_nvmetcp.c

## Purpose
`qed_nvmetcp.c` implements the QED NVMe/TCP offload operations exported to upper protocol drivers. It starts and stops the firmware NVMeTCP function, manages driver-side connection handles, posts connection ramrods, exposes LL2/filter helpers, and wires task initialization helpers into `struct qed_nvmetcp_ops`.

## Important APIs/Data Structures
- `qed_get_nvmetcp_ops()` exports `qed_nvmetcp_ops_pass`; `qed_put_nvmetcp_ops()` is a no-op release hook.
- `qed_nvmetcp_alloc()`, `qed_nvmetcp_setup()`, and `qed_nvmetcp_free()` allocate, initialize, and destroy `struct qed_nvmetcp_info`.
- `qed_sp_nvmetcp_func_start()` and `qed_sp_nvmetcp_func_stop()` post `NVMETCP_RAMROD_CMD_ID_INIT_FUNC` and `DESTROY_FUNC`.
- Connection operations include `qed_nvmetcp_acquire_conn()`, `qed_nvmetcp_release_conn()`, `qed_nvmetcp_offload_conn()`, `qed_nvmetcp_update_conn()`, `qed_nvmetcp_destroy_conn()`, and `qed_nvmetcp_clear_conn_sq()`.
- `struct qed_hash_nvmetcp_con` maps public handles to `struct qed_nvmetcp_conn` in `cdev->connections`.

## Control Flow
Start allocates firmware function state through an SPQ init ramrod, registers the TCP ULP async callback, sets `QED_FLAG_STORAGE_STARTED`, initializes the connection hash, and optionally returns task memory layout from the context manager. Connection acquisition allocates a TCP ULP CID, obtains or allocates a connection object and its R2T/UHQ/XHQ chains, stores it in the hash table, and returns a handle, firmware CID, and optional doorbell address. Offload/update/destroy/clear operations resolve the handle, copy caller parameters into `qed_nvmetcp_conn`, populate the matching firmware ramrod, and post it synchronously. Stop requires all hashed connections to be released before posting the function destroy ramrod.

## Dependencies
The file depends on QED SPQ ramrod infrastructure, context manager CID/TID helpers, chain allocation, LL2 operations, MCP/device info helpers, register address macros, and firmware layout definitions from QED HSI and NVMeTCP interface headers. It also depends on `qed_nvmetcp_fw_funcs.c` for task initialization functions placed in the exported ops table.

## Integration Points
The exported ops table bridges the core QED device to the Linux NVMe/TCP offload client. It integrates with LLH source/destination TCP port filters, LL2 queues, the per-device connection hash, and the firmware async event ring. `qed_sp_nvmetcp_func_start()` uses PF NVMeTCP parameters to bind queues, completion queues, BDQ resources, LL2 OOO queue IDs, TCP timers, and global queue parameter DMA addresses.

## Risks
Stop refuses to proceed when any connection remains hashed, so client leaks directly block shutdown. `qed_nvmetcp_get_hash()` is used without an explicit lock around hash traversal, so callers must respect the expected serialization. Allocation and release split CIDs, hash nodes, chains, and free-list reuse; error paths must keep these resources balanced. Offload parameter copying assumes caller-provided DMA addresses, SGL tables, IP version fields, and TCP options are already valid for firmware.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_QED_NVMETCP` and exported symbols resolved. Runtime test signals include start/stop ramrod success, handle acquisition/release with no residual hash entries, successful offload/update/terminate ramrods, and async callback delivery through the registered event handler.
