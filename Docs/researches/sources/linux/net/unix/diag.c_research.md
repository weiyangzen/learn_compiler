# Research: sources/linux/net/unix/diag.c

## Purpose
This file implements the UNIX socket SOCK_DIAG netlink interface. It lets diagnostic tools dump all AF_UNIX sockets or request one socket by inode, returning selected attributes such as name, VFS inode/device, peer, listener icons, receive/write queue lengths, memory info, shutdown state, and UID.

## Important APIs/data structures
- `unix_diag_handler` is a `struct sock_diag_handler` registered for `AF_UNIX`.
- `sk_diag_fill()` builds `struct unix_diag_msg` plus optional netlink attributes controlled by `struct unix_diag_req.udiag_show`.
- Attribute helpers include `sk_diag_dump_name()`, `sk_diag_dump_vfs()`, `sk_diag_dump_peer()`, `sk_diag_dump_icons()`, `sk_diag_show_rqlen()`, and `sk_diag_dump_uid()`.
- `unix_diag_dump()` iterates per-net UNIX hash buckets using `cb->args` as dump position; `unix_diag_get_exact()` looks up one socket by inode and validates its cookie.

## Control flow
- Module init registers the handler with `sock_diag_register()`, and exit unregisters it.
- A netlink request with `NLM_F_DUMP` starts `netlink_dump_start()` with `unix_diag_dump()`.
- A non-dump request enters `unix_diag_get_exact()`, validates a nonzero inode, searches all hash buckets, checks the socket cookie, grows the reply buffer up to a page if needed, and unicasts the response.
- During dump, each bucket is locked while sockets are filtered by requested states and rendered into the skb.

## Dependencies
- Depends on netlink SOCK_DIAG, AF_UNIX internals from `af_unix.h`, UAPI `<linux/unix_diag.h>`, VFS dentry/inode data, user namespaces for UID munging, and TCP state constants reused by AF_UNIX.
- Uses `unix_peer_get()`, `unix_inq_len()`, and `unix_outq_len()` from `af_unix.c`.

## Integration points
- Built as `unix_diag.o` when `CONFIG_UNIX_DIAG` is enabled.
- User-space tools such as `ss -x` interact with this module through `NETLINK_SOCK_DIAG`.
- Queue length reporting mirrors AF_UNIX receive/send queue semantics implemented in `af_unix.c`.

## Risks
- Dump iteration must preserve bucket/offset state correctly or netlink dumps can skip or repeat sockets.
- Attribute construction happens under a mix of hash locks and per-socket locks; VFS path, peer, and listener queue access must avoid races with close/accept.
- Exact lookup scans every bucket, so large socket counts can be expensive.
- Reply buffer growth stops before `PAGE_SIZE`; very large listener icon lists or attribute sets can still fail with `-EMSGSIZE`.

## Test/build signals
- Build/load `unix_diag` and run SOCK_DIAG dump and exact-inode queries for stream, datagram, seqpacket, listening, connected, and unnamed sockets.
- Verify requested `UDIAG_SHOW_*` flags independently and together.
- Race-oriented tests should close sockets while dumping and accept connections while requesting listener icons.
