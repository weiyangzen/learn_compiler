# Research: sources/linux/tools/testing/vsock/vsock_uring_test.c

## Purpose
This file tests AF_VSOCK stream transmission through io_uring. It covers normal `sendmsg` and `sendmsg_zc` paths with page-aligned and partially unaligned iovec layouts.

## Important APIs/Data Structures
The key structure is `struct vsock_io_uring_test`, containing an iovec pattern and count. Important helpers are `vsock_io_uring_client()`, `vsock_io_uring_server()`, stream normal/zerocopy test callbacks, and the `test_cases[]` array. It uses liburing APIs including `io_uring_queue_init()`, `io_uring_register_buffers()`, `io_uring_prep_sendmsg()`, `io_uring_prep_sendmsg_zc()`, `io_uring_prep_readv()`, `io_uring_submit()`, and `io_uring_wait_cqe()`.

## Control Flow
`main()` parses the same control options as other vsock tests, initializes the control socket, and dispatches via `run_tests()`. The client connects, optionally enables zerocopy, allocates test iovecs, submits one send request, waits for completion, sends a data hash over the control socket, and closes. The server accepts, repeatedly submits readv operations until all expected bytes arrive, hashes the data, and compares it with the client hash.

## Dependencies
It depends on liburing, the shared vsock utility/control/timeout objects, `msg_zerocopy_common.h` for enabling/checking zerocopy support indirectly, and Linux AF_VSOCK stream sockets.

## Integration Points
Built as `vsock_uring_test` with `-luring`. It uses the same command-line/control protocol as `vsock_test`, so host and guest peers run matching modes.

## Risks
The code assumes successful CQEs represent positive byte counts and does not deeply validate negative `cqe->res` paths. io_uring feature availability, liburing version, registered buffer support, and transport zerocopy support can vary across systems.

## Test/Build Signals
Build requires liburing headers and library. Runtime success is matching hashes for both iovec patterns in normal and zerocopy modes, plus final `run_tests()` completion.
