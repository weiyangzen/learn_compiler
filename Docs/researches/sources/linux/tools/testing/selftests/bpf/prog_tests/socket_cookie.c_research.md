# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/socket_cookie.c

## Purpose
This test verifies socket-cookie based map updates across cgroup and tracing BPF programs. It checks that a client socket's cookie entry is populated with a value derived from the client's local port.

## Important APIs/data structures
`struct socket_cookie` holds a `cookie_key` and `cookie_value` read from the skeleton map `socket_cookies`. The `socket_cookie_prog` skeleton exposes cgroup programs `set_cookie` and `update_cookie_sockops`, a tracing program `update_cookie_tracing`, and a cookie map.

## Control flow
`test_socket_cookie()` loads the skeleton, joins `/socket_cookie`, attaches two cgroup programs and one tracing program, starts an IPv6 TCP server, connects a client, looks up the client FD in the `socket_cookies` map, reads the client's local port with `getsockname()`, and compares the map value to `(port << 8) | 0xFF`.

## Dependencies
Dependencies include cgroup attachment support, tracing attach support, IPv6 loopback TCP helpers, `SO_COOKIE`/socket-cookie map semantics in the BPF program, and generated skeleton code.

## Integration points
The file integrates cgroup socket hooks, sock_ops or related cookie update logic, tracing updates, and a userspace validation map lookup keyed by socket FD.

## Risks
The test assumes the BPF program's value encoding remains synchronized with user-space expectation. Connection setup or cgroup attach failure prevents map population. Local port byte order must match the BPF-side computation.

## Test/build signals
Passing requires all program attachments, server/client creation, successful map lookup by client FD, successful `getsockname()`, and exact `cookie_value` match.
