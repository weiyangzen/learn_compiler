# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sockopt_inherit.c

## Purpose
This file tests inheritance of BPF-managed custom socket options across listen, connect, and accept paths. It verifies which custom values propagate from a listening socket to accepted children and which remain listener-only.

## Important APIs/data structures
It defines custom level `SOL_CUSTOM` and option IDs `CUSTOM_INHERIT1`, `CUSTOM_INHERIT2`, and `CUSTOM_LISTENER`. Key helpers are `verify_sockopt()`, `custom_cb()`, `server_thread()`, and `run_test()`. The test uses `sockopt_inherit` skeleton programs `_getsockopt` and `_setsockopt`, `network_helper_opts.post_socket_cb`, pthread condition variables, and network helpers `start_server_addr()` and `connect_to_fd()`.

## Control flow
`test_sockopt_inherit()` joins a cgroup and calls `run_test()`. `run_test()` loads the skeleton, sets page size in BSS, attaches get/set sockopt programs to the cgroup, creates a server socket with `custom_cb()` seeding all custom options, starts a listener thread, connects a client, checks client-side values, and joins the server. The server thread verifies listener values, accepts a client, and checks inherited versus listener-only options on the accepted socket.

## Dependencies
Dependencies include cgroup and network helper libraries, pthreads, IPv4 loopback sockets, and the generated `sockopt_inherit` skeleton.

## Integration points
The test integrates cgroup sockopt hooks with the generic network helper server lifecycle. The BPF object communicates page-size information through BSS and handles custom-level options that the kernel would not otherwise implement.

## Risks
Thread synchronization is essential: the client connects only after the server has attempted `listen()`. Accepted socket inheritance semantics are narrow, so BPF program changes can easily make listener-only state leak to children or fail to copy inheritable state.

## Test/build signals
Passing signals are successful cgroup attach, successful custom setsockopt calls during socket creation, expected values of 1 for inheritable options on listener and accepted sockets, expected 0 for listener-only state on accepted and connecting sockets, and clean thread return status.
