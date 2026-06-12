# Research: sources/linux/net/compat.c

## Purpose

`compat.c` implements 32-bit compatibility support for socket syscalls on 64-bit kernels. It translates compat message headers and control messages, handles compat SCM_RIGHTS fd passing, converts old timestamp control payloads when needed, and exposes compat syscall wrappers for send/receive and legacy `socketcall`.

## Important APIs and Data Structures

- `struct compat_msghdr`, `struct compat_mmsghdr`, and `struct compat_cmsghdr` represent 32-bit user ABI message structures.
- `__get_compat_msghdr()` copies scalar fields from an already fetched compat msghdr into a kernel `struct msghdr`, converts compat pointers, handles optional address saving, validates name length and iov count, and marks control data as user-backed.
- `get_compat_msghdr()` copies the user msghdr and imports the compat iovec into `msg_iter`.
- `cmsghdr_from_user_compat_to_kern()` converts a user compat control-message buffer into native kernel cmsghdr layout, using a stack buffer or socket allocation.
- `put_cmsg_compat()` emits one native kernel control payload into a compat user cmsghdr, including old 32-bit timestamp conversions when required.
- `scm_detach_fds_compat()` installs received file descriptors into a compat SCM_RIGHTS control message and destroys the SCM cookie.
- Compat syscall entry points wrap `__sys_sendmsg`, `__sys_sendmmsg`, `__sys_recvmsg`, `__sys_recvfrom`, `__sys_recvmmsg`, and the legacy multiplexed `socketcall`, always setting `MSG_CMSG_COMPAT` where control-message layout matters.
- `nas[]` records legacy socketcall argument byte counts for audit and user-copy bounds.

## Control Flow

Compat send/recvmsg starts by copying the 32-bit msghdr, translating scalar fields and compat pointers, optionally copying the sockaddr to kernel memory or preserving the user address for receive paths, then importing the iovec with the correct iterator direction. Control-message conversion first walks the compat cmsghdr list to validate each entry and compute the native aligned length, allocates native storage if the supplied stack buffer is too small, then performs a second pass that copies headers and payloads into native layout.

On receive, `put_cmsg_compat()` checks remaining user control-buffer space, converts old timeval/timespec payloads for 32-bit time ABIs when needed, truncates and sets `MSG_CTRUNC` if space is short, writes the compat header and payload, then advances `msg_control_user` and `msg_controllen`. `scm_detach_fds_compat()` computes how many fds fit, installs them with close-on-exec handling, writes a compat SCM_RIGHTS header if any descriptors were delivered, sets truncation if not all descriptors fit, and destroys the SCM cookie.

The compat syscall wrappers mostly cast compat user pointers to the native syscall helpers and add `MSG_CMSG_COMPAT`. `COMPAT_SYSCALL_DEFINE2(socketcall)` validates the legacy operation number, copies the expected 32-bit arguments, audits them, and dispatches to the appropriate native helper with compat pointer conversion.

## Dependencies

The file depends on kernel syscall, compat, socket, usercopy, audit, security, file, SCM, IPv4/IPv6, sock allocation, timestamp ABI, and net compatibility headers. It uses `compat_ptr()`, `copy_from_user()`, `copy_to_user()`, `get_user()`, `put_user()`, `import_iovec()`, `move_addr_to_kernel()`, `sock_kmalloc()`, `sock_kfree_s()`, and native socket syscall helpers.

## Integration Points

This file is part of the networking syscall ABI layer. Native socket implementations receive normalized `struct msghdr` and native control-message buffers after these helpers run. SCM_RIGHTS integrates with descriptor installation and file lifetime management. Audit hooks observe legacy `socketcall` arguments. The `MSG_CMSG_COMPAT` flag informs lower layers that user control-message layout is compat-sized.

## Risks

Control-message length and alignment handling is security-sensitive because malformed compat cmsghdrs come from user memory. Two-pass conversion must keep the computed native length identical to the copied length to avoid buffer overrun or underrun. Truncation semantics must advance user control pointers consistently or receivers can see corrupted ancillary data. Timestamp conversion depends on `COMPAT_USE_64BIT_TIME` and old socket option types. `socketcall` argument counts must remain synchronized with syscall numbering. SCM fd delivery must handle partial success and close-on-exec flags without leaking file references.

## Test and Build Signals

Build requires `CONFIG_COMPAT` networking syscall support and optional `CONFIG_COMPAT_32BIT_TIME` coverage. Useful tests include compat sendmsg/recvmsg with no control data, multiple ancillary messages with 32-bit alignment, malformed cmsg lengths, short receive control buffers setting `MSG_CTRUNC`, SCM_RIGHTS delivery with too many fds, old timestamp option conversion, recvmmsg time64 and time32 paths, and legacy socketcall dispatch for each supported operation.
