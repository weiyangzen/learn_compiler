# Research: sources/linux/tools/testing/vsock/vsock_test_zerocopy.c

## Purpose
This file provides the `MSG_ZEROCOPY` test callbacks used by the main vsock regression suite. It validates stream and seqpacket zerocopy sends, fallback-copy cases, invalid iovec behavior, empty error queue behavior, and a virtio coalescence corruption scenario.

## Important APIs/Data Structures
The main data structure is `struct vsock_test_data`, which records stream-only status, expected zerocopy mode, `SO_ZEROCOPY` enablement, expected `sendmsg()` errno, and an iovec pattern. Public callbacks include stream/seqpacket client/server pairs, empty-errqueue pairs, and mangle/corruption pairs.

## Control Flow
Generic `test_client()` connects, optionally enables `SO_ZEROCOPY`, allocates test iovecs, sends with `MSG_ZEROCOPY`, validates errno and byte counts, polls for error-queue completion, writes a hash over the control channel, and closes. Generic `test_server()` accepts, reads expected data, computes a hash, compares the remote hash, and syncs `DONE`. Specialized tests probe empty errqueue and mixed copy/zerocopy data integrity.

## Dependencies
It depends on `control.c`, `timeout.c`, `util.c`, `msg_zerocopy_common.c`, Linux error queue UAPI, sockios, mmap, poll, and stream/seqpacket support in the running vsock transport.

## Integration Points
The functions are declared by `vsock_test_zerocopy.h` and referenced by `vsock_test.c` test cases. The file is linked into `vsock_test` by the Makefile.

## Risks
Expected zerocopy versus copy fallback behavior is transport and kernel-version sensitive. Invalid iovec cases rely on mmap/munmap patterns and expected errno. The mangle test encodes knowledge of virtio transport copy length behavior through `GOOD_COPY_LEN`.

## Test/Build Signals
Passing tests show matching hashes and expected zerocopy completion flags. Failures report unexpected `sendmsg()` errno, missing `POLLERR`, completion mode mismatch, hash mismatch, or corrupted received data.
