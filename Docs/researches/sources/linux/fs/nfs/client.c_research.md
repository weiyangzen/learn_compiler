# Research: sources/linux/fs/nfs/client.c

## Purpose
`client.c` manages shared NFS client objects and mounted NFS server records. It registers NFS protocol versions, allocates and shares `nfs_client` instances, creates RPC clients, initializes mount/server state, probes filesystem information, maintains global/per-net client and volume lists, exposes procfs status, and tears resources down.

## Important APIs/Data Structures
- Version registry: `find_nfs_version()`, `get_nfs_version()`, `put_nfs_version()`, `register_nfs_version()`, and `unregister_nfs_version()`.
- Client lifecycle: `nfs_alloc_client()`, `nfs_get_client()`, `nfs_init_client()`, `nfs_mark_client_ready()`, `nfs_put_client()`, and `nfs_free_client()`.
- RPC setup: `nfs_init_timeout_values()`, `nfs_create_rpc_client()`, and `nfs_init_server_rpcclient()`.
- Server lifecycle: `nfs_alloc_server()`, `nfs_create_server()`, `nfs_clone_server()`, and `nfs_free_server()`.
- Server configuration/probing: `nfs_init_server()`, `nfs_server_set_init_caps()`, `nfs_probe_fsinfo()`, `nfs_probe_server()`, and `nfs_server_set_fsinfo()`.
- Per-net/procfs functions initialize client lists and render `/proc/net/nfsfs/servers` and `/proc/net/nfsfs/volumes`.

## Control Flow
1. Protocol modules register their `nfs_subversion` and RPC version pointers. `find_nfs_version()` may request-load `nfsvN` and then pins the module.
2. `nfs_get_client()` searches the per-net shared client list under `nfs_client_lock`; if a matching client is initializing it waits, otherwise it either returns the ready shared client or allocates/inserts a new one and calls protocol-specific `init_client`.
3. Client allocation stores address, hostname, protocol, transport security policy, net namespace, minor version, flags, and localio state.
4. `nfs_create_rpc_client()` builds the base RPC client from client init data and mount flags, while `nfs_init_server_rpcclient()` clones it with the mount's selected auth flavor.
5. `nfs_create_server()` allocates a server, initializes client and mount parameters, probes fsinfo/pathconf/trunking, normalizes namesize/capabilities, records FSID, inserts the server into client/per-net lists, and sets mount time.
6. `nfs_clone_server()` creates a new server sharing the source `nfs_client`, copies user mount data, creates a new auth-flavored RPC client, probes the destination filehandle, starts lockd where relevant, and inserts it into lists.
7. Teardown removes list entries, destroys lockd/RPC clients/sysfs entries, drops client references, credentials, automount timer refs, and frees the server after an RCU grace period.

## Dependencies
- SUNRPC client, transport, metrics, auth, TLS/xprt security, and backchannel headers.
- NFS protocol ops supplied through `struct nfs_subversion` and `struct nfs_rpc_ops`.
- Lockd for NFSv2/v3 locking integration.
- NFSv4/pNFS/delegation support under config guards for callback ids, data server cache, pNFS queues, and NFSv4 capabilities.
- VFS mount/fs_context structures, procfs seq_file APIs, sysfs helpers, fscache state, and network namespace state.

## Integration Points
- Mount code uses `nfs_create_server()` for new NFSv2/v3 volumes and clone paths use `nfs_clone_server()`.
- NFSv4 code uses the same client/server list and capability infrastructure through protocol ops.
- Callback and delegation code iterate `clp->cl_superblocks`; this file owns insertion/removal and RCU synchronization for that list.
- Procfs exposes active client/server state for observability.
- Sysfs links server objects to their base and per-mount RPC clients.

## Risks
- Client sharing correctness depends on a long match predicate: address/xprt switch address, protocol, version, minor version, DS flag, and transport security policy must all match.
- Initialization state transitions use waitqueues and memory barriers; consumers must wait for `nfs_client_init_is_complete()` before trusting fields.
- Error paths in server creation must release partially initialized RPC clients, lockd hosts, sysfs ids, credentials, and client references.
- `nfs_alloc_server()` can leak `s_sysfs_id` if `nfs_alloc_iostats()` fails after ID allocation, because the early error path frees the server directly.
- Procfs list rendering holds `nfs_client_lock`; expensive peer string formatting or future changes must not sleep unexpectedly under that lock.

## Test/Build Signals
- Build across NFSv2/v3/v4, with and without procfs, pNFS, localio, RDMA, UDP disablement, and NFSv4.2 xattr support.
- Mount tests should cover shared-client reuse, failed initialization wakeups, RPC client creation flags, fsinfo/pathconf probing, clone mounts, lockd setup, and teardown.
- Procfs smoke tests should validate `/proc/net/nfsfs/servers`, `/proc/net/nfsfs/volumes`, and legacy `/proc/fs/nfsfs` symlinks.
