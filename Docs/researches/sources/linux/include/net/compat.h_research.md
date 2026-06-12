# Research: sources/linux/include/net/compat.h

## Purpose
`compat.h` defines 32-bit userspace compatibility structures and conversion APIs for networking syscalls on 64-bit kernels.

## Important APIs/data structures
Important structures include `compat_msghdr`, `compat_mmsghdr`, `compat_cmsghdr`, `compat_rtentry`, `compat_group_req`, `compat_group_source_req`, and `compat_group_filter`. Declared APIs include `__get_compat_msghdr`, `get_compat_msghdr`, `put_cmsg_compat`, and `cmsghdr_from_user_compat_to_kern`.

## Control flow
Compat syscall paths read 32-bit user layouts, convert pointer-sized fields and alignment-sensitive socket address/group filter data into native kernel structures, process the request, then write control messages back in compat layout when needed.

## Dependencies
The header depends on `linux/compat.h`, socket structures, user pointer compatibility types, and packed/aligned sockaddr storage.

## Integration points
It integrates socket send/receive, control messages, multicast group APIs, and legacy route ioctl compatibility with the native networking stack.

## Risks
Risks are ABI layout drift, packed/aligned sockaddr mismatches, user pointer truncation/extension errors, and incorrect control-message length handling.

## Test/build signals
Build signals require compat syscall support. Runtime tests should exercise 32-bit sendmsg/recvmsg, cmsg conversion, multicast group filters, and route ioctl compatibility on a 64-bit kernel.
