# Research: sources/linux/tools/perf/trace/beauty/include/linux/socket.h

## Purpose
This header is a tools-side copy of Linux socket definitions used by perf trace beauty code to format socket syscall arguments and related constants without depending directly on host kernel headers.

## Important APIs/data structures
It defines socket address and message structures such as `struct sockaddr`, `struct sockaddr_unsized`, `struct linger`, `struct msghdr`, `struct user_msghdr`, `struct mmsghdr`, `struct cmsghdr`, and `struct ucred`. It also defines control message macros, address family constants `AF_*`, protocol family aliases `PF_*`, message flags `MSG_*`, socket levels `SOL_*`, and syscall helper prototypes.

## Control flow
There is no ordinary runtime control flow except inline helpers and macros for ancillary data traversal. `__cmsg_nxthdr()` computes the next control-message header with bounds checking, `cmsg_nxthdr()` wraps it for `struct msghdr`, and `msg_data_left()` returns remaining iterator bytes.

## Dependencies
The header includes arch socket definitions, socket ioctls, UIO support, Linux types/compiler annotations, and UAPI socket definitions. It references kernel-only types through forward declarations and prototypes.

## Integration points
Perf trace beauty code uses these constants and structures to generate or compile socket family, level, message flag, and sockaddr formatters. The local copy supports stable tools builds even when host headers differ.

## Risks
Header drift from the kernel can cause perf to miss new socket families, levels, or flags. Because this is a broad kernel header copy, many declarations are irrelevant to perf trace but can still affect build compatibility. Conditional `CONFIG_COMPAT` changes `MSG_CMSG_COMPAT`.

## Test/build signals
Build success confirms the copied header is self-contained for tools/perf. Runtime signals include correct symbolic socket families, levels, message flags, and ancillary-data-related formatting in perf trace.
