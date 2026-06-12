# Research: sources/linux/tools/testing/selftests/net/af_unix/so_peek_off.c

## Purpose
This kselftest verifies AF_UNIX `SO_PEEK_OFF` behavior for stream, datagram, and seqpacket socketpairs. It checks how repeated `MSG_PEEK` calls advance the peek offset and how consuming reads reset it.

## Important APIs/Data Structures
The fixture contains sender and receiver fds. Variants cover `SOCK_STREAM`, `SOCK_DGRAM`, and `SOCK_SEQPACKET`. Macros wrap `send`, `recv`, `getsockopt(SO_PEEK_OFF)`, and forked asynchronous sends. Setup uses `SO_RCVTIMEO_NEW` and initializes `SO_PEEK_OFF` to zero.

## Control Flow
Tests send one or two chunks, peek partial data, assert the offset after each peek, then perform consuming receives and assert the offset returns to zero. Blocking variants fork a delayed sender to force the receive path to wait and retry. Overlap tests distinguish stream coalescing from datagram/seqpacket boundary behavior.

## Dependencies
It depends on AF_UNIX support for `SO_PEEK_OFF`, receive timeouts, fork, and close-range cleanup.

## Integration Points
The file is built by the AF_UNIX Makefile and covers internal AF_UNIX receive behavior, including the stream read retry path called out in comments.

## Risks
The async macro forks child processes that inherit sockets; failures can be harder to diagnose if children exit after assertions. Behavior differs by socket type, so expected strings encode both offset and packet-boundary semantics.

## Test/Build Signals
Pass means peek offsets advance by observed bytes and reset after consuming reads for all variants. Failures indicate queue traversal, boundary handling, timeout, or offset reset regressions.
