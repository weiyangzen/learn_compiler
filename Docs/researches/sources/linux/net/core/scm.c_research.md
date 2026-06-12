# Research: sources/linux/net/core/scm.c

## Purpose

`scm.c` implements common socket-level ancillary control message handling. It validates and sends `SOL_SOCKET` control messages, manages passed file descriptors and credentials, emits control messages on receive, supports timestamping control messages, and handles UNIX-socket-specific pidfd delivery.

## Important APIs and Data Structures

- `struct scm_cookie` carries credentials, optional `struct pid`, security id, and optional `struct scm_fp_list` for file descriptor passing.
- `struct scm_fp_list` stores referenced `struct file *` entries, a user reference for accounting, UNIX-socket inflight metadata when enabled, and count/max fields.
- Send-side APIs include `__scm_send()`, `scm_check_creds()`, `scm_fp_copy()`, and `scm_replace_pid()`.
- Lifetime helpers include `__scm_destroy()` and `scm_fp_dup()`.
- Receive/output helpers include `put_cmsg()`, `put_cmsg_notrunc()`, `put_cmsg_scm_timestamping64()`, `put_cmsg_scm_timestamping()`, `scm_detach_fds()`, `scm_recv()`, and `scm_recv_unix()`.
- Optional security hooks are wrapped by `scm_passec()` and `scm_has_secdata()` under `CONFIG_SECURITY_NETWORK`.

## Control Flow

`__scm_send()` iterates all control message headers in an outgoing `msghdr`. It rejects malformed headers with `CMSG_OK()`, ignores non-`SOL_SOCKET` levels, accepts `SCM_RIGHTS` only for `PF_UNIX`, copies and references file descriptors with `scm_fp_copy()`, and accepts `SCM_CREDENTIALS` only after `scm_check_creds()` confirms the task is allowed to claim the supplied pid, uid, and gid. Credential pid replacement registers the pid with pidfs before storing it in the cookie. Any error destroys already-collected SCM state.

`put_cmsg()` emits a control message into either user memory or kernel memory, handles compat messages through `put_cmsg_compat()`, sets `MSG_CTRUNC` when the receiver's control buffer is absent or too small, and advances the `msg_control` pointer and remaining length. `put_cmsg_notrunc()` converts insufficient space into `-ETOOSMALL`. Timestamp helpers convert internal ktime values to old or new timestamping ABI structures before calling `put_cmsg()`.

`scm_detach_fds()` installs received file descriptors into the receiver using `scm_recv_one_fd()`, honoring `MSG_CMSG_CLOEXEC` and compat mode. It fills one `SCM_RIGHTS` cmsg for the descriptors that fit, marks `MSG_CTRUNC` for omitted descriptors, and then destroys the original descriptor list because successfully detached files have new references.

Receive-side common flow starts in `__scm_recv_common()`. If the caller supplied no control buffer, it marks truncation when credentials, pidfd, file descriptors, or security data would have been delivered, destroys the cookie, and stops. Otherwise it emits credentials when enabled on the socket, emits security context when requested and configured, and detaches file descriptors. `scm_recv()` then drops credential references; `scm_recv_unix()` also emits `SCM_PIDFD` through `scm_pidfd_recv()` when the UNIX socket requested pidfd passing.

## Dependencies

The file depends on socket and message header definitions, credential and namespace helpers, pid and pidfs infrastructure, file descriptor installation helpers, UNIX socket helpers, security LSM hooks, compat cmsg helpers, timestamp structures, user-copy helpers, `io_uring` file detection, UID accounting, and SKB/socket core definitions.

## Integration Points

UNIX domain sockets use this code for `SCM_RIGHTS`, credentials, and pidfd passing. Generic socket receive paths call `scm_recv()` to return credentials, security labels, and timestamps. LSM integration supplies `SCM_SECURITY`. Pid namespaces and pidfs integrate through credential pid replacement and pidfd generation. File descriptor tables integrate through `fget_raw()`, `get_file()`, `fd_install()`, and `put_unused_fd()`.

## Risks

Ancillary buffer sizing is security-sensitive: truncated control messages must advance lengths correctly and set `MSG_CTRUNC` without overrunning user buffers. File descriptor passing must keep references balanced across partial failures, duplication, and receive installation. Credential validation must use the correct user and pid namespaces or permit spoofing. `io_uring` files are explicitly rejected; removing that guard would change FD-passing safety assumptions. `scm_pidfd_recv()` allocates an fd before `put_cmsg()`, so its cleanup path must release both fd slot and file reference when output fails.

## Test and Build Signals

Build signals include successful builds with `CONFIG_UNIX`, `CONFIG_SECURITY_NETWORK`, compat cmsg support, pidfs, and io_uring enabled or disabled as applicable. Runtime signals include UNIX socket `SCM_RIGHTS` send/receive with truncation, invalid fd rejection, credential spoofing permission tests across namespaces, pidfd receive behavior, timestamping cmsg delivery for old and new ABIs, LSM security label delivery, and reference-leak checks around error and partial-detach paths.
