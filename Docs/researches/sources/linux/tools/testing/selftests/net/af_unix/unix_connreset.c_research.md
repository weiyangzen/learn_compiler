# Research: sources/linux/tools/testing/selftests/net/af_unix/unix_connreset.c

## Purpose
This kselftest documents AF_UNIX close and reset behavior. It verifies EOF versus `ECONNRESET` for stream and seqpacket sockets, and confirms datagram sockets do not report connection reset on peer close.

## Important APIs/Data Structures
The fixture stores server, client, and accepted child fds. Variants cover `SOCK_STREAM`, `SOCK_DGRAM`, and `SOCK_SEQPACKET`. The test uses a pathname socket at `/tmp/af_unix_connreset.sock`, nonblocking clients, `accept`, `send`, `recv`, and kselftest XFAIL for a datagram-inapplicable embryo case.

## Control Flow
Setup creates, binds, optionally listens, and connects a client to the server. The `eof` test closes the accepted peer or datagram server and checks EOF for connection-oriented sockets versus `EAGAIN` for datagram. The unread-data test sends data, closes the peer before server-side read, and expects `ECONNRESET` only for stream/seqpacket. The closed-embryo test closes the listening server before accept and expects client `ECONNRESET`.

## Dependencies
It depends on AF_UNIX pathname sockets, nonblocking receive semantics, and kselftest harness support for XFAIL exit.

## Integration Points
It is built by the AF_UNIX Makefile and acts as behavioral documentation for AF_UNIX reset semantics.

## Risks
Using a fixed `/tmp` path can conflict with stale files, mitigated by unlink in setup/teardown. The datagram embryo case deliberately exits XFAIL, so harness interpretation matters.

## Test/Build Signals
Pass means expected EOF, `ECONNRESET`, or `EAGAIN` appears per socket type. Failures indicate changed close/reset propagation.
