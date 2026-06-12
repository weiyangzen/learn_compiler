# Research: sources/linux/tools/testing/vsock/vsock_diag_test.c

## Purpose
This file is a vsock diagnostic selftest for the `NETLINK_SOCK_DIAG` interface. It verifies that the kernel reports no sockets, listening sockets, and established sockets with expected states and inode mappings.

## Important APIs/Data Structures
The central data structure is `struct vsock_stat`, wrapping `struct vsock_diag_msg` in a Linux `list_head`. Key helpers are `send_req()`, `recv_resp()`, `read_vsock_stat()`, `find_vsock_stat()`, `check_no_sockets()`, `check_num_sockets()`, and `check_socket_state()`.

## Control Flow
`main()` parses shared client/server options, initializes the control socket, then uses `run_tests()`. Tests query the diagnostic netlink dump, compare list size and socket state, and for connected sockets coordinate client/server shutdown with control `DONE` messages.

## Dependencies
It depends on Linux netlink sock-diag UAPI (`linux/sock_diag.h`, `linux/vm_sockets_diag.h`), TCP state constants, the vsock utility library, timeout handling, and the control channel. The running kernel must support vsock diag.

## Integration Points
Built as `vsock_diag_test` by the vsock Makefile. Its test case array follows the common `struct test_case` runner contract, so command-line behavior matches `vsock_test`.

## Risks
Diagnostic output can include unrelated vsock sockets, causing count assertions to fail if the environment is not isolated. Inode matching depends on `vdiag_ino` matching `fstat()` results. Netlink dump format and permissions can vary by kernel configuration.

## Test/Build Signals
Passing cases print `ok` for `No sockets`, `Listen socket`, and `Connect`. Failures print socket dumps, unexpected states, netlink errors, or missing socket inode messages.
