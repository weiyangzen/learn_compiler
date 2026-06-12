# Research: sources/linux/tools/testing/selftests/net/so_netns_cookie.c

## Purpose
`so_netns_cookie.c` validates that `SO_NETNS_COOKIE` returns nonzero and distinct cookies for sockets created in different network namespaces.

## Important APIs and Data Structures
The test uses two TCP sockets, `sock1` before namespace unshare and `sock2` after `unshare(CLONE_NEWNET)`. Cookies are stored as `uint64_t cookie1` and `cookie2`. A local fallback defines `SO_NETNS_COOKIE` as `71` if headers lack it.

## Control Flow
The program creates a TCP socket, reads its netns cookie with `getsockopt(SOL_SOCKET, SO_NETNS_COOKIE)`, rejects zero, unshares into a new network namespace, creates another TCP socket, reads its cookie, rejects zero, and then fails if the two cookies are identical.

## Dependencies
It depends on Linux network namespaces, `SO_NETNS_COOKIE` kernel support, TCP sockets, and privilege or user namespace configuration sufficient for `CLONE_NEWNET`.

## Integration Points
This is a standalone socket option selftest. It includes its own fallback option number to allow building against older userspace headers while running on kernels that implement the option.

## Risks
Running without permission to unshare a network namespace fails even if `SO_NETNS_COOKIE` works. A kernel without the socket option fails at `getsockopt`. The program exits on first error and may leave the first socket open on early failure paths.

## Test/Build Signals
Success exits `0` silently. Failures print `function:line:<message>: <errno text>` to stderr through `pr_err` and return `1`.
