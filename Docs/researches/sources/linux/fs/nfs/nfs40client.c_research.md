# Research: sources/linux/fs/nfs/nfs40client.c

## Purpose
`nfs40client.c` implements NFSv4.0 client initialization/shutdown, callback-path recovery, and server trunking discovery. It manages the v4.0 slot table and reconciles clients that prove to represent the same server.

## Important APIs/Data Structures
- `nfs40_init_client()` allocates and initializes `cl_slot_tbl`.
- `nfs40_shutdown_client()` tears down and frees the v4.0 slot table.
- `nfs40_handle_cb_pathdown()` marks the lease expired and expires all delegations.
- `nfs4_schedule_path_down_recovery()` schedules state-manager recovery after callback path failure.
- `nfs40_discover_server_trunking()` sends SETCLIENTID and walks the per-net client list.
- Internal helpers compare verifiers and swap callback identifiers in `struct nfs_net`.

## Control Flow
Initialization allocates a slot table and calls `nfs4_setup_slot_table()`. Trunking discovery sends SETCLIENTID using the per-net callback port, records returned clientid/confirm, then `nfs40_walk_client_list()` compares the new client against existing clients under `nfs_client_lock`. Candidate matches are tested with SETCLIENTID_CONFIRM; success swaps callback identifiers if needed, updates confirmation verifier, marks the existing client ready, and schedules lease renewal.

## Dependencies
The file depends on NFSv4 client/session/callback/delegation helpers, `internal.h`, `netns.h`, and `nfs40.h`. It uses per-network namespace `nfs_client_list` and `cb_ident_idr`.

## Integration Points
`nfs40proc.c` exposes these functions through `nfs_v4_0_minor_ops`. Generic NFSv4 state manager code calls callback-path recovery and trunking discovery hooks.

## Risks
Client list traversal and callback ID swapping require correct locking and reference handling. Misidentifying trunked servers can merge unrelated clients; failing to merge real trunked clients duplicates state. Callback path recovery intentionally returns delegations, so false positives can degrade performance.

## Test/Build Signals
Runtime signals include successful NFSv4.0 client initialization, clean shutdown, SETCLIENTID/CONFIRM trunking discovery, callback ID stability after trunking, delegation return on callback path down, and recovery scheduling after timeouts or `CB_PATH_DOWN`.
