# Research: sources/linux/fs/lockd/svcshare.c

## Purpose
`svcshare.c` implements lockd server handling for DOS-style NLM share reservations. These are separate from POSIX byte-range locks and track per-host owner-handle access/mode reservations on an `nlm_file`.

## Important APIs/Data Structures
The key exported functions are `nlmsvc_share_file()`, `nlmsvc_unshare_file()`, and `nlmsvc_traverse_shares()`. The important data structure is `struct nlm_share`, held in a singly linked list at `nlm_file->f_shares`. Each share records an `nlm_host`, owner handle (`s_owner`), access mask (`s_access`), mode mask (`s_mode`), and `s_next`.

`nlm_cmp_owner()` compares an existing share's owner handle against the request owner (`xdr_netobj`) by length and memory contents.

## Control Flow
`nlmsvc_share_file()` scans existing shares on the file. If it finds the same host and owner, it reuses that share by moving to update. Otherwise it checks conflicts against all existing shares using NLM share access/mode compatibility: `argp->fsm_access` is rejected when it conflicts with another share's deny mode, and vice versa. If no conflict is found, it allocates a new `nlm_share`, links it into `file->f_shares`, stores a host reference, and copies the owner handle into inline storage.

`nlmsvc_unshare_file()` walks the share list looking for the same host and owner. On match it unlinks the share, releases the host reference, frees the object, and returns granted; otherwise it still returns granted because unshare is idempotent from the protocol's perspective. `nlmsvc_traverse_shares()` removes shares whose host matches a cleanup predicate.

## Dependencies
This file depends on `lockd.h` and `share.h` for NLM share constants, host reference helpers, and core structures. It uses slab allocation and SUNRPC types indirectly through the lockd headers. It is called by NLMv1/v3 handlers in `svcproc.c` and NLMv4 handlers in `svc4proc.c`.

## Integration Points
Share state is integrated with file lifetime in `svcsubs.c`; `nlm_file_inuse()` checks `file->f_shares`, and cleanup traversal calls `nlmsvc_traverse_shares()` alongside blocked locks and POSIX locks. Host resource cleanup (`FREE_ALL`, reboot, unmount, invalidate) depends on this file removing matching share reservations so `nlm_file` objects can close.

## Risks
The conflict logic is compact and protocol-specific; changing access/mode bit interpretation can permit incompatible opens or reject valid reservations. Owner data is copied with `memcpy()` into `share->s_owner.data`, so structure sizing must remain compatible with maximum owner handle lengths expected by callers. There is no explicit locking inside this file; callers rely on `nlm_file` traversal and service serialization context to avoid concurrent mutation.

## Test/Build Signals
Build signals are successful linkage of `nlmsvc_share_file()` from `svcproc.c` and `svc4proc.c`. Runtime tests should cover adding a share, updating an existing share with the same host/owner, conflicting access/mode pairs returning `nlm_lck_denied`, unshare idempotency, and cleanup via FREE_ALL or host invalidation. File cleanup should show no lingering `f_shares`.
