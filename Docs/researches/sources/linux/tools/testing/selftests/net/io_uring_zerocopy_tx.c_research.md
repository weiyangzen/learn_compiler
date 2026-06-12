# Research: sources/linux/tools/testing/selftests/net/io_uring_zerocopy_tx.c

## Purpose
This executable drives transmit-side `io_uring` send and zerocopy-send traffic for network selftests. It connects to a configured IPv4 or IPv6 destination and repeatedly submits normal sends, zerocopy sends, fixed-buffer zerocopy sends, or a random mix.

## Important APIs and Data Structures
Global configuration controls corking, mode, request batch size, family, payload length, port, runtime, destination address, and aligned payload storage. Modes are `MODE_NONZC`, `MODE_ZC`, `MODE_ZC_FIXED`, and `MODE_MIXED`. The core APIs are `io_uring_queue_init()`, `io_uring_register_buffers()`, `io_uring_prep_send()`, `io_uring_prep_sendzc()`, `io_uring_submit()`, `io_uring_wait_cqe()`, `IORING_RECVSEND_FIXED_BUF`, `IORING_CQE_F_MORE`, and `IORING_CQE_F_NOTIF`.

## Control Flow
`main()` parses options and dispatches TCP or UDP. `do_test()` fills a deterministic alphabet payload. `do_tx()` opens and connects a socket, initializes an io_uring, registers the payload as a fixed buffer, then loops until the runtime expires. Each loop optionally enables UDP corking, queues `cfg_nr_reqs` sends, submits them, disables corking, consumes completions, tracks extra zerocopy notification CQEs, tolerates `-EAGAIN`, and finally drains outstanding notifications.

## Dependencies
It depends on Linux io_uring send zerocopy support, the selftests `io_uring/mini_liburing.h` shim, socket APIs, IPv4/IPv6 headers, and peer receiver setup supplied by the shell wrapper.

## Integration Points
`io_uring_zerocopy_tx.sh` launches this binary inside one namespace and pairs it with `msg_zerocopy` in another namespace. Its stdout/stderr throughput line is informational; correctness mainly comes from completion validation and receiver success.

## Risks
The test assumes zerocopy notification ordering and completion flags match kernel semantics. Runtime uses `cfg_runtime_ms / 1000` in rate reporting, so very short runtimes would be unsafe, though current parsing adds a 200 ms margin to whole seconds. Mixed mode uses `rand()` without a fixed seed.

## Test/Build Signals
Build requires mini-liburing and UAPI support for `IORING_OP_SEND_ZC`. Runtime failures call `error(1, ...)` for queue setup, registration, submit count mismatch, invalid CQE flags, send errors other than `EAGAIN`, or missing notifications; success prints transmit statistics and exits zero.
