# Research: sources/linux/tools/testing/vsock/vsock_test.c

## Purpose
This file is the main AF_VSOCK regression suite. It covers stream and seqpacket semantics, shutdown behavior, buffering, ioctls, message boundaries, `MSG_PEEK`, `SO_RCVLOWAT`, `SO_LINGER`, zerocopy integration, transport edge cases, and historical bug reproductions.

## Important APIs/Data Structures
The file defines many paired client/server callbacks in a `struct test_case test_cases[]` array. It uses shared utilities from `util.h`, zerocopy callbacks from `vsock_test_zerocopy.h`, `control_*()` synchronization, `send_buf()`/`recv_buf()`, socket options, ioctls `SIOCOUTQ`/`SIOCINQ`, mmap-created invalid buffers, pthreads for signal interruption stress, and transport bitmasks from `get_transports()`.

## Control Flow
`main()` parses client/server mode, CID, port, listing, skip, and pick options, then initializes the control socket and calls `run_tests()`. Each test case performs a tightly synchronized scenario: one side listens or connects, control markers sequence race-sensitive steps, and assertions terminate on unexpected errno, byte count, data hash, poll flags, or state.

## Dependencies
It depends on Linux AF_VSOCK stream and seqpacket sockets, socket buffer options, Linux sockios, pthreads, fcntl nonblocking mode, signal handling, and the shared zerocopy module. Some tests depend on specific transports, transport availability from `/proc/kallsyms`, or kernel support for newer options.

## Integration Points
Built as `vsock_test` with `-lpthread`. It includes `vsock_test_zerocopy.c` callbacks via separate object linkage and uses the common test-runner protocol so both peers must execute the same test list with the same skip/pick configuration.

## Risks
The suite is timing and environment sensitive: control mismatches, slow transports, unrelated vsock state, missing transport callbacks, or unsupported ioctls can cause skips or failures. Several tests intentionally stress races and historical crash paths, so they may expose kernel warnings rather than clean user-space failures.

## Test/Build Signals
Primary signal is each named test printing `ok` and the final `COMPLETED` barrier succeeding. Build signal is successful link against `vsock_test_zerocopy.o`, `timeout.o`, `control.o`, `util.o`, `msg_zerocopy_common.o`, and pthreads.
