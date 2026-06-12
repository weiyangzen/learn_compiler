# Research: sources/linux/tools/testing/vsock/msg_zerocopy_common.c

## Purpose
This file centralizes validation of vsock `MSG_ZEROCOPY` completion records read from the socket error queue. It is shared by zerocopy tests, io_uring zerocopy tests, and the performance sender.

## Important APIs/Data Structures
The public function is `vsock_recv_completion(int fd, const bool *zerocopied)`. It uses `recvmsg(..., MSG_ERRQUEUE)`, `struct cmsghdr`, and `struct sock_extended_err` with `SO_EE_ORIGIN_ZEROCOPY` and `SO_EE_CODE_ZEROCOPY_COPIED`.

## Control Flow
The function prepares a control buffer, reads one error-queue message, validates the cmsg level/type, validates extended-error origin and errno, then optionally checks whether the completion indicates true zerocopy or fallback-copy according to the caller's expected boolean.

## Dependencies
It depends on Linux error queue UAPI (`linux/errqueue.h`), socket ancillary data macros, and constants declared or shimmed by `msg_zerocopy_common.h`.

## Integration Points
Callers use this after `poll()` reports `POLLERR` on a socket that used `MSG_ZEROCOPY`. It provides a consistent interpretation of zerocopy completion for plain sendmsg, io_uring sendmsg_zc, and benchmark paths.

## Risks
The function assumes the error queue entry is the expected zerocopy completion and exits on any deviation. Ancillary buffer size is fixed, and tests may need updates if kernel completion encoding changes.

## Test/Build Signals
Passing zerocopy tests indicate valid errqueue parsing and expected `SO_EE_CODE_ZEROCOPY_COPIED` semantics. Failures emit explicit messages for missing cmsg, wrong level/type/origin, nonzero error, or unexpected copy/zerocopy mode.
