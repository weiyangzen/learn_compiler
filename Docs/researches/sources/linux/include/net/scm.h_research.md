# Research: sources/linux/include/net/scm.h

## Purpose
This header defines socket control-message credential and file-descriptor passing support, especially for UNIX-domain sockets and ancillary data.

## Important APIs/data structures
- `SCM_MAX_FD` caps the number of passed file descriptors at 253.
- `struct scm_creds` holds pid, uid, and gid credentials.
- `struct scm_fp_list` tracks passed `struct file *` references, counts, maximum, owning user, and optional UNIX graph/inflight metadata.
- `struct scm_cookie` carries credentials, optional fd list, pid reference, and optional security id.
- APIs include `scm_send()`, `__scm_send()`, `scm_recv()`, `scm_recv_unix()`, `scm_detach_fds()`, `scm_fp_dup()`, and destroy helpers.

## Control flow
`scm_send()` zeroes a cookie, marks uid/gid invalid, optionally captures current task credentials, captures datagram peer security data when enabled, and parses ancillary data only if `msg_controllen` is positive. Receivers detach file descriptors into userspace and later destroy pid/fd references through `scm_destroy()`.

## Dependencies
The header depends on limits, socket, credentials, file references, security hooks, pid references, namespaces, signal/task state, and compat support. It calls `receive_fd()`, `get_pid()`, `put_pid()`, and `security_socket_getpeersec_dgram()` when configured.

## Integration points
It is the common ancillary-data layer for socket implementations that pass `SCM_RIGHTS`, credentials, and security labels. `CONFIG_UNIX` adds inflight graph fields used by UNIX fd-passing garbage collection.

## Risks
Reference ownership is the main risk: pid and file references must be paired with destroy paths. Forced credentials rely on current task state. `scm_recv_one_fd()` must validate the userspace pointer and can return `-EFAULT`.

## Test/build signals
Build variants should cover `CONFIG_UNIX`, `CONFIG_SECURITY_NETWORK`, and compat. Runtime signals include UNIX socket fd passing, credential passing with forced creds, security label delivery, and cleanup when send or receive fails.
