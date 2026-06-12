# Research: sources/linux/fs/nfsd/nfsd.h

## Purpose
`nfsd.h` is the central NFSD service header. It declares service lifecycle APIs, protocol version controls, common void XDR helpers, NFS error constants, selected NFSv4 state hooks, and shared runtime configuration used by the NFS server implementation.

## Important APIs/Data Structures
- Version constants: `NFSD_MINVERS`, `NFSD_MAXVERS`, and `NFSD_SUPPORTED_MINOR_VERSION`.
- Service APIs: `nfsd_svc`, `nfsd_dispatch`, `nfsd_create_serv`, `nfsd_destroy_serv`, `nfsd_shutdown_threads`, and thread-count helpers.
- Version APIs: `nfsd_vers`, `nfsd_minorversion`, `nfsd_reset_versions`, and `nfsd_support_version`.
- `struct nfsd_genl_rqstp` is a compact request snapshot used for rpc-status netlink reporting, including addresses, flags, xid, program/version/procedure, and a short NFSv4 compound operation list.
- `struct nfsd_thread_local_info` stores per-thread dispatch state such as cache type and delegation breaker pointer.
- `struct nfsdfs_client` is a kref-managed object embedded in per-client debug filesystem directories.
- Pre-XDR error constants map many NFSv2/v3/v4 errors to big-endian status words.

## Control Flow
The header does not implement service flow, but it defines the contracts used by `nfssvc.c` and `nfsctl.c`: userspace configuration calls service/thread/version helpers, RPC processing calls `nfsd_dispatch`, and pseudo-filesystem client directories use the `nfsdfs_client` APIs.

When `CONFIG_NFSD_V4` is enabled, this header exposes state startup/shutdown, recovery directory, laundromat workqueue, delegation-return wait, and attribute support helpers. Without v4 support, inline no-op stubs preserve buildability for shared code.

## Dependencies
- Linux core types, mounts, NFS protocol headers, SUNRPC service/xprt/message headers, and RPC address helpers.
- NFSD-local `export.h`, `netns.h`, and `stats.h`.
- UAPI debug and protocol error constants.

## Integration Points
- `nfssvc.c` defines most declared service/version symbols.
- `nfsctl.c` uses configuration declarations and `struct nfsd_genl_rqstp`.
- `nfsfh.c`, `nfsproc.c`, and XDR code use the pre-encoded status constants.
- NFSv4 implementation files use the v4 state hooks and supported-attribute masks.

## Risks
- Error constants are wire-format values; mixing host-endian and big-endian status values would corrupt RPC replies.
- The v4 stubs must match enabled implementations closely enough that common code compiles and behaves safely when `CONFIG_NFSD_V4` is off.
- `NFSD_SUPPORTED_MINOR_VERSION` gates many loops; changing it requires matching protocol tables and supported attribute logic.

## Test/Build Signals
- Compile matrix should include NFSD with and without v4, ACL, localio, debugfs, security labels, POSIX ACLs, and pNFS.
- Static checking should catch endian misuse around `__be32` status constants.
- Runtime service tests indirectly validate these declarations through nfsd startup, version negotiation, and request dispatch.
