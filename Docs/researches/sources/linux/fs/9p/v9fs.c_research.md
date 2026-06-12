# Research: sources/linux/fs/9p/v9fs.c

## Purpose
Owns 9P filesystem module registration, mount/session option parsing, transport selection, session initialization, and session teardown.

## Important APIs/data structures
Important data structures are `struct v9fs_session_info`, `struct v9fs_context`, mount option tables, cache/access/protocol option enums, and transport/client option blocks. Key APIs include `v9fs_parse_param`, `v9fs_session_init`, `v9fs_session_close`, `v9fs_session_cancel`, `v9fs_session_begin_cancel`, `v9fs_show_options`, `v9fs_init`, and `v9fs_exit`.

## Control flow
Mount context parsing fills session and client option structures. Session initialization selects or references a 9P transport, creates the client, negotiates msize/protocol, attaches the root fid, applies access/cache defaults, initializes rename locking and session metadata, and optionally acquires cache state. Teardown cancels in-flight requests, clunks root/session fids through normal fid ownership, releases transports, and unregisters the filesystem at module exit.

## Dependencies
Depends on fs_context parameter parsing, net/9p client and transport modules, cache helpers, module init/exit, and VFS filesystem registration.

## Integration points
Called from `vfs_super.c` during mount creation and from superblock teardown paths. It bridges user mount options to net/9p protocol behavior used by all VFS operation files.

## Risks
Option interactions are a risk: access mode, protocol version, cache mode, direct I/O, msize, uid/gid defaults, and transport options must remain coherent. Failed session initialization must unwind transport/client/cache allocations without leaking fids.

## Test/build signals
Build signal is `CONFIG_9P_FS`. Runtime signals include successful `mount -t 9p`, correct `show_options`, protocol negotiation, transport module reference handling, and clean unmount/cancel behavior.
