# Research: sources/linux/net/9p/trans_fd.c

## Purpose
`trans_fd.c` implements the 9P file descriptor transport family: `tcp`, `unix`, and explicit `fd` mounts. It adapts stream sockets or user-supplied read/write file descriptors into the `p9_trans_module` interface used by the 9P client.

## Important APIs and Data Structures
The transport exports three `struct p9_trans_module` instances: `p9_tcp_trans`, `p9_unix_trans`, and `p9_fd_trans`. Each provides `create`, `close`, `request`, `cancel`, `cancelled`, and `show_options` callbacks.

`struct p9_trans_fd` stores the read and write `struct file` objects plus an embedded `struct p9_conn`. `struct p9_conn` is the mux state: sent and unsent request lists, current read/write request pointers, header scratch storage, poll wait entries, work items, and scheduling bits. `p9_conn_cancel()` centralizes error teardown by marking sent and unsent requests as errors and invoking `p9_client_cb()`.

## Control Flow
Creation selects a backend: `p9_fd_create_tcp()` parses the mount source and opens a kernel TCP socket, `p9_fd_create_unix()` opens a Unix stream socket, and `p9_fd_create()` accepts existing file descriptors from parsed mount options. All successful paths call `p9_conn_create()`, which initializes lists, work items, poll callbacks, and initial readiness bits.

Requests enter through `p9_fd_request()`, are appended to `unsent_req_list`, and then `p9_poll_mux()` schedules write work when the file is writable. `p9_write_work()` moves requests to `req_list`, writes as much of the 9P frame as possible, and reschedules on partial writes or `EAGAIN`.

Read readiness schedules `p9_read_work()`. It first reads a 9P header into `tmp_buf`, parses size and tag, looks up the matching request with `p9_tag_lookup()`, switches to the request receive buffer, then completes the request via `p9_client_cb(..., REQ_STATUS_RCVD)`.

## Dependencies
The file depends on the 9P core headers (`net/9p/9p.h`, `client.h`, `transport.h`), VFS file operations (`kernel_read`, `kernel_write`, `vfs_poll`, `fget`, `fput`), socket creation and connect helpers, namespace-aware address parsing, and workqueue/poll wait infrastructure.

## Integration Points
The module registers transport names `tcp`, `unix`, and `fd` through `v9fs_register_trans()` in `p9_trans_fd_init()` and unregisters them at exit. Mount option display is exposed through `p9_fd_show_options()`. The 9P client integrates through request tags, request reference handling, client status transitions, and callback completions.

## Risks
The code relies on careful status transitions across poll callbacks, read work, write work, and cancellation. A tag mismatch, oversized response, missing receive buffer, short I/O error, or poll error cancels the whole connection. The explicit fd path mutates `O_NONBLOCK` on supplied files and marks the data race intentional, so concurrent users of the same fd can still produce broken mounts.

## Test and Build Signals
Build coverage comes from enabling the 9P network transport options that compile this file and verifying `MODULE_ALIAS_9P("tcp")`, `"unix"`, and `"fd"` modules load. Runtime signals include successful 9P mounts over TCP, Unix sockets, and fd pairs, mount option rendering for non-default ports/fds, cancellation handling during flushes, and disconnect behavior on malformed replies.
