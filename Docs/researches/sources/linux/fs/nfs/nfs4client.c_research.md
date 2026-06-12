# Research: sources/linux/fs/nfs/nfs4client.c

## Purpose

This file manages NFSv4 client and server lifecycle. It allocates and initializes `struct nfs_client`, handles callbacks and sessions, creates data-server clients for pNFS, detects client/session trunking, constructs `struct nfs_server` instances for mounts/referrals, limits negotiated I/O and xattr sizes, and updates transport/client bindings during migration.

## Important APIs and Data Structures

- `nfs4_alloc_client()` allocates and initializes an NFSv4 client record, RPC client, callback identity, renewal work, pNFS lists, and idmapping.
- `nfs4_free_client()` and internal shutdown helpers release renewd, sessions, callbacks, idmap state, data-server clients, and owner/scope data.
- `nfs41_init_client()` allocates an NFSv4.1+ session and marks it initializing.
- `nfs4_find_or_create_ds_client()` returns an RPC client for pNFS data-server I/O with a requested auth flavor.
- `nfs4_set_client()`, `nfs4_set_ds_client()`, and `nfs4_update_server()` bind servers to NFS clients.
- `nfs4_create_server()` and `nfs4_create_referral_server()` build full server records for normal mounts and referrals.
- `nfs4_session_limit_rwsize()` and `nfs4_session_limit_xasize()` clamp mount sizes based on negotiated fore-channel limits.

## Control Flow

Client allocation starts with `nfs_alloc_client()`, validates the requested minor version, initializes NFSv4-specific locks/lists/work, creates an RPC client with Kerberos integrity first and AUTH_UNIX fallback, derives a callback address if needed, and attaches idmap state. Minor-version initialization then calls `cl_mvops->init_client()` and starts the callback service. For v4.1+, session creation is staged so session recovery can complete initialization when a `SEQUENCE` is used.

Mount setup allocates an `nfs_server`, copies mount options into it, creates or reuses an `nfs_client` via `nfs4_set_client()`, initializes the server RPC client with the selected auth flavor, then runs common setup. Common setup allocates delegation state, initializes the session, probes the root filehandle via `nfs4_get_rootfh()`, probes server attributes/capabilities, clamps sizes, inserts the server into global lists, and installs an NFSv4-specific destroy callback.

Trunking detection compares client IDs, server owner major/minor IDs, and server scope. Existing matching clients are reused; alternate transports can be added to an older client if minor-version ops provide a trunking hook. Migration updates switch the RPC transport first, then replace the server's NFS client binding and reprobe the server.

## Dependencies

This file depends on SunRPC clients/transports/authentication, NFS callback services, pNFS session and layout infrastructure, idmapping from `nfs4idmap.c`, sysfs helpers, mount context data, NFS server probing helpers, and namespace/migration support. It consumes declarations from `nfs4_fs.h` and minor-version operations from `nfs_v4_minor_ops[]`.

## Integration Points

- `nfs4getroot.c` is called during common server setup to obtain and validate the pseudo-root filehandle.
- `nfs4idmap.c` is called from client allocation and shutdown through `nfs_idmap_new()` and `nfs_idmap_delete()`.
- `nfs4namespace.c` referral creation uses `nfs4_create_referral_server()` and migration can call `nfs4_update_server()`.
- `nfs42xdr.c` provides xattr overhead constants used by `nfs4_session_limit_xasize()`.
- Callback lookup helpers `nfs4_find_client_ident()` and `nfs4_find_client_sessionid()` are used by callback service paths.

## Risks

Lifecycle ordering is the central risk. Client resources are tracked by `cl_res_state` bits, so shutdown must only tear down initialized resources and must do so in an order that does not leave callbacks, renewd work, sessions, or idmap pipes referencing freed state. Trunking and client reuse occur while walking shared client lists and may wait for in-progress initialization; reference counts and locks must be precise. Session and transport migration change live connectivity, so failed updates must restore server list membership. Size clamping must avoid unsigned underflow if negotiated channel sizes are smaller than protocol overhead.

## Test/Build Signals

Build coverage involves NFSv4.0, v4.1, v4.2, pNFS, RDMA, TCP/TLS, and sysfs/callback configurations. Runtime signals include successful NFSv4 mounts, callback startup/shutdown, idmap pipe creation, session creation, data-server I/O, trunking messages, referral mounts, migration transport replacement, and negotiated `rsize`/`wsize`/xattr-size clamping.
