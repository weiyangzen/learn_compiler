# Research: sources/linux/include/linux/socket.h

## Purpose
This header provides the kernel's core socket data structures, ancillary-data helpers, address-family constants, and message buffer layouts layered on top of architecture and UAPI socket definitions.

## Important APIs/data structures
Key structures include `struct sockaddr`, `struct sockaddr_unsized`, `struct linger`, `struct msghdr`, `struct user_msghdr`, `struct mmsghdr`, `struct cmsghdr`, and `struct ucred`. Ancillary-data helpers include `CMSG_ALIGN`, `CMSG_DATA`, `CMSG_SPACE`, `CMSG_LEN`, `CMSG_FIRSTHDR`, `CMSG_NXTHDR`, `CMSG_OK`, `for_each_cmsghdr`, `__cmsg_nxthdr()`, and `msg_data_left()`. The file defines `SCM_RIGHTS`, `SCM_CREDENTIALS`, `SCM_SECURITY`, `SCM_PIDFD`, and `AF_*` constants through `AF_MAX`.

## Control flow
Socket send/receive paths populate `msghdr` with names, iterators, control buffers, flags, and optional async state. Ancillary-data iteration starts at `CMSG_FIRSTHDR()` and advances through `cmsg_nxthdr()`, which uses aligned lengths and rejects headers extending beyond the provided control buffer.

## Dependencies
It depends on arch socket constants, socket ioctls, `iov_iter`, kernel integer types, compiler annotations, and UAPI socket ABI definitions.

## Integration points
Networking code, protocol implementations, syscall paths, and in-kernel socket users use these layouts to exchange addresses, scatter/gather data, and control messages.

## Risks
`struct sockaddr` is deprecated for in-kernel flexible callbacks because `sa_data` is fixed at 14 bytes. Ancillary-data callers must still verify `cmsg_len` before using payload data. User-control buffers are represented separately from kernel-control buffers with `msg_control_is_user`.

## Test/build signals
Build signals include successful compilation across architectures because `sa_family_t` and storage sizes are arch/UAPI-bound. Runtime signals include correct parsing of control messages and stable address-family values.
