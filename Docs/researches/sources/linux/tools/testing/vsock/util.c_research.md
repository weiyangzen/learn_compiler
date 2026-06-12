# Research: sources/linux/tools/testing/vsock/util.c

## Purpose
This file is the shared utility library for vsock selftests. It handles signal setup, argument parsing, AF_VSOCK bind/connect/accept helpers, robust send/receive assertions, test-case synchronization, iovec test allocation, socket option verification, and transport detection.

## Important APIs/Data Structures
Public APIs include `init_signals()`, `parse_cid()`, `parse_port()`, `vsock_*connect*()`, `vsock_*accept*()`, `vsock_wait_remote_close()`, `vsock_ioctl_int()`, `send_buf()`, `recv_buf()`, `run_tests()`, `list_tests()`, `skip_test()`, `pick_test()`, `hash_djb2()`, `alloc_test_iovec()`, socket-option checkers, `enable_so_zerocopy_check()`, `enable_so_linger()`, and `get_transports()`. It uses `struct test_case`, `struct test_opts`, `struct sockaddr_vm`, `struct iovec`, and transport bitmasks from `util.h`.

## Control Flow
Connection helpers coordinate with the control socket, then bind/listen/connect AF_VSOCK sockets with timeouts. `send_buf()` and `recv_buf()` loop until expected byte counts or expected negative errno. `run_tests()` performs a full client/server barrier before each test, honors skip flags, dispatches client or server callbacks, and performs a final completion barrier. Iovec helpers mmap patterned valid/invalid buffers for zerocopy and io_uring tests.

## Dependencies
The file depends on Linux vsock UAPI, `timeout.c`, `control.c`, epoll, ioctl, mmap, and `/proc/kallsyms` for transport detection. It expects `SIGALRM` and `SIGPIPE` handling to be process-wide.

## Integration Points
Nearly every vsock test binary links this file. It is the common contract for how tests synchronize, select cases, validate send/receive behavior, and identify loaded transports.

## Risks
Most helpers terminate the process on errors, which simplifies tests but reduces composability. Pointer arithmetic on `void *` relies on GNU C mode. `/proc/kallsyms` may be restricted, causing transport-detection failures. `run_tests()` requires both peers to use matching test arrays and skip/pick decisions.

## Test/Build Signals
Signals include `ok` after each test, skipped output for selected tests, and final `COMPLETED` barrier success. Build failures usually indicate missing UAPI constants, lib/include drift, or incompatible compiler settings.
