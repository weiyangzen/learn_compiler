# Research: sources/linux/tools/testing/selftests/net/af_unix/unix_connect.c

## Purpose
This test verifies AF_UNIX connect behavior for pathname and abstract socket addresses across network namespace changes. It covers stream and datagram sockets.

## Important APIs/Data Structures
The fixture stores server/client fds and the address family. Variants define socket type, `sun_path` bytes, address length, namespace flags, and expected errno. The test uses `struct sockaddr_un`, `offsetof(..., sun_path)`, `bind`, `listen`, `unshare(CLONE_NEWNET)`, and `connect`.

## Control Flow
The test creates and binds a server in the current namespace. Stream variants listen. It then optionally unshares a new network namespace, creates the client socket, and attempts to connect to the original address. Pathname sockets are expected to remain connectable after netns unshare because the filesystem path remains visible; abstract sockets in a new netns are expected to fail with `ECONNREFUSED`.

## Dependencies
It depends on AF_UNIX sockets, network namespaces, and filesystem cleanup for pathname socket `test`.

## Integration Points
This binary is part of AF_UNIX selftests and captures the namespace split between pathname and abstract AF_UNIX addressing.

## Risks
The hard-coded pathname `test` can collide if run in a dirty directory, though teardown removes it for pathname variants. Namespace unshare may be denied by system policy.

## Test/Build Signals
Pass means each variant's `connect` result matches its encoded `err`. Failures identify regressions in abstract socket namespace isolation or pathname socket visibility.
