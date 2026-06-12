# Research: sources/linux/fs/ocfs2/cluster/heartbeat.h

## Purpose
This header defines the internal OCFS2 heartbeat interface used by nodemanager, network, quorum, DLM, and filesystem code. It supplies heartbeat timing constants, callback types, callback registration structures, region configfs allocation, membership queries, and lifecycle hooks.

## Important APIs and Data Structures
Constants include `O2HB_REGION_TIMEOUT_MS`, `O2HB_MAX_REGION_NAME_LEN`, `O2HB_LIVE_THRESHOLD`, default/minimum dead thresholds, `O2HB_MAX_WRITE_TIMEOUT_MS`, and `O2HB_CB_MAGIC`. `enum o2hb_callback_type` distinguishes node-down and node-up callbacks. `struct o2hb_callback_func` stores callback function, data, priority, type, list node, and magic value.

Public functions allocate/free the heartbeat configfs group, initialize callback structs, register/unregister callbacks, fill the live-node bitmap, initialize/exit heartbeat, query node heartbeating status, stop all regions, list region UUIDs, and test global-heartbeat mode.

## Control Flow
Consumers call `o2hb_setup_callback()` before registration, then `o2hb_register_callback()` with an optional region UUID. Heartbeat code serializes callback invocation and membership map reads. Configfs setup code calls `o2hb_alloc_hb_set()` when creating a cluster and `o2hb_free_hb_set()` during teardown. Module lifecycle calls `o2hb_init()` and `o2hb_exit()`.

## Dependencies
The header includes the public on-disk heartbeat block header and uses Linux configfs, list, bitmap, and integer types through included kernel headers. Its implementation depends on `heartbeat.c`, nodemanager, o2net, and quorum code.

## Integration Points
Network code uses callbacks to connect/disconnect peers as nodes become live or dead. DLM and filesystem users use registration to pin heartbeat regions while cluster resources depend on them. Quorum logic consumes heartbeat transitions and disk timeouts.

## Risks
The dead threshold is global and may only safely change before regions are active. Callback registration requires a correctly initialized magic field and non-linked list node. Region UUID semantics differ between local and global heartbeat modes, so callers must pass the correct value for their domain.

## Test and Build Signals
Build signals include all cluster components compiling against these declarations. Runtime signals include callback priority ordering, correct live-node bitmaps, rejected invalid callback types, and proper behavior when switching between local and global heartbeat before active regions exist.
