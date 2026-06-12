# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_iscsi.c

## Purpose
`qed_iscsi.c` implements QED's iSCSI offload provider. It starts and stops the iSCSI function in firmware, allocates and tracks offloaded connections, posts iSCSI/TCP ramrods, exposes storage ops to upper layers, provides BDQ producer addresses, collects per-storm iSCSI statistics, and exports `qed_get_iscsi_ops`.

## Important APIs and Data Structures
- `struct qed_iscsi_conn` is the internal connection object. It holds list state, CID/fwid, queue chains (`r2tq`, `xhq`, `uhq`), DMA buffers for upload/termination, SQ PBL address, TCP offload state, iSCSI update fields, MAC/IP/port state, queue ids, and termination flags.
- `struct qed_hash_iscsi_con` links public handles to `qed_iscsi_conn` objects in `cdev->connections`.
- Lifecycle helpers include `qed_iscsi_alloc`, `qed_iscsi_setup`, `qed_iscsi_free`, `qed_iscsi_start`, and `qed_iscsi_stop`.
- Connection helpers include acquire/release, offload, update, clear SQ, destroy, MAC update, and lower-level SPQ ramrod builders.
- Stats helpers read Tstorm, Mstorm, Ustorm, Xstorm, Ystorm, and Pstorm iSCSI counters through `qed_memcpy_from`.
- `qed_iscsi_ops_pass` is the exported operations table returned by `qed_get_iscsi_ops`.

## Control Flow
Function start builds an `ISCSI_RAMROD_CMD_ID_INIT_FUNC` SPQ request, validates requested queues against available iSCSI CQs, fills queue, BDQ, timer, task, debug, and LL2 resource parameters, stores the async event callback, registers a TCP ULP async callback, and posts the ramrod. Stop posts `DESTROY_FUNC`, unregisters the async callback, and clears the storage-started flag after ensuring all connections were returned.

Connection acquire allocates a hash wrapper, obtains a TCP ULP CID from context management, reuses or allocates a `qed_iscsi_conn`, zeros all connection queues and upload buffers, computes `conn_id` and `fw_cid`, inserts it into the hash table, and optionally returns the doorbell address. Offload copies upper-layer TCP/iSCSI parameters into the connection, sets default offload flags, builds an `OFFLOAD_CONN` ramrod, fills PQ ids, PBL addresses, MAC/IP/TCP state, and posts it. Update, terminate, clear SQ, and MAC update follow the same SPQ request pattern.

Stats collection acquires a PTT with atomic or sleepable behavior, reads each storm statistics block using offsets from `qed_iro_hsi.h`, converts little-endian/regpair counters, and releases the PTT. Protocol stats for MCP are reduced to PDU and byte counters.

## Dependencies
This file depends on QED context management, SPQ, LL2, interrupt status block mapping, hardware PTT/memory access, IRO offsets, MCP stats types, chains, SR-IOV helpers, register definitions, Linux DMA APIs, hash/list/spinlock helpers, and the public `linux/qed/qed_iscsi_if.h` interface.

## Integration Points
Upper-layer storage drivers obtain the ops table via `qed_get_iscsi_ops`, call `start`, acquire connection handles, offload/update/destroy connections, push BDQ producers through returned addresses, and query stats. Firmware completions arrive through the SPQ and async event registration. Interrupt setup is used indirectly through `qed_get_igu_sb_id` for CQ/CMDQ status block numbers.

## Risks
Connection ownership spans the hash table, free list, CIDs, DMA buffers, and chains; missed release prevents function stop. `qed_iscsi_change_mac` looks up the connection but does not copy the passed `mac` into `con->remote_mac` before posting the MAC update, so callers relying on that parameter should be reviewed. Offload parameter copying is large and endian-sensitive. Function stop refuses to proceed if any connection remains in the hash. Stats collection can fail if no PTT is available, especially in atomic context.

## Test and Build Signals
Build signals require `CONFIG_QED_ISCSI` interfaces, SPQ ramrod structures, chain APIs, and IRO stats definitions. Runtime signals include successful `INIT_FUNC` and `DESTROY_FUNC` ramrods, successful CID acquisition/release, valid doorbell and BDQ producer addresses, working async event callbacks, empty connection hash at stop, and nonzero or coherent iSCSI storm counters during traffic.
