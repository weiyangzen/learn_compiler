# Research: sources/linux/tools/testing/selftests/net/af_unix/scm_inq.c

## Purpose
This test verifies `SO_INQ` ancillary reporting for AF_UNIX sockets. It expects `SCM_INQ` control messages to report the same queued-byte count as `SIOCINQ` on stream sockets, and expects non-stream socket types to reject the option.

## Important APIs/Data Structures
The fixture contains a two-fd socketpair. Variants exercise `SOCK_STREAM`, `SOCK_DGRAM`, and `SOCK_SEQPACKET`. Helpers use `setsockopt(SO_INQ)`, `recvmsg`, `struct cmsghdr`, `SCM_INQ`, and `ioctl(SIOCINQ)`.

## Control Flow
Setup creates a nonblocking AF_UNIX socketpair for each type. The test enables `SO_INQ` on the receiver. For datagram and seqpacket variants, it asserts `ENOPROTOOPT` and returns. For stream sockets, it verifies an initial zero `SIOCINQ`, sends 100 fixed-size chunks, then receives each chunk and checks that the `SCM_INQ` integer equals the ioctl-reported queued-byte count.

## Dependencies
It depends on AF_UNIX stream support for `SO_INQ`, ancillary control message delivery, and the socket ioctl layer.

## Integration Points
It is built with the AF_UNIX selftests and provides regression coverage for stream receive metadata used by applications that need in-queue byte visibility.

## Risks
The test assumes all 100 sends succeed on a nonblocking stream socketpair. It also assumes only stream sockets support this option.

## Test/Build Signals
Pass means stream receives contain a valid `SOL_SOCKET`/`SCM_INQ` cmsg and non-stream variants fail with `ENOPROTOOPT`. Failures indicate unsupported option behavior, cmsg truncation/layout changes, or mismatched queue accounting.
