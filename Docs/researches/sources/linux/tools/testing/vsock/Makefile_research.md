# Research: sources/linux/tools/testing/vsock/Makefile

## Purpose
This Makefile builds the vsock selftest binaries and benchmark utility. It defines normal test targets, io_uring support, compiler flags, cleanup, and optional install behavior.

## Important APIs/Data Structures
The important targets are `all`, `test`, `vsock_test`, `vsock_diag_test`, `vsock_uring_test`, `vsock_perf`, `clean`, and `install`. Object dependencies wire shared support files such as `timeout.o`, `control.o`, `util.o`, `msg_zerocopy_common.o`, and `vsock_test_zerocopy.o`.

## Control Flow
`all` builds `test` and `vsock_perf`; `test` builds the three test binaries. Per-target `LDLIBS` adds `-lpthread` for `vsock_test` and `-luring` for `vsock_uring_test`. `install` copies binaries only when `VSOCK_INSTALL_PATH` is set.

## Dependencies
The build uses kernel tools include paths `../../include` and `../../../usr/include`, plus local headers in the same directory. It requires liburing for the io_uring test and pthreads for tests using thread-based stress cases.

## Integration Points
This file is the build entry for `tools/testing/vsock` and is expected to be invoked from the kernel selftests/tools build flow or directly from the directory. Generated `.d` dependency files are included for incremental rebuilds.

## Risks
`-Werror` makes warning drift fatal, including warnings from newer libc or kernel UAPI headers. Missing liburing breaks only the io_uring target but still affects `test`. Install fails intentionally unless `VSOCK_INSTALL_PATH` is configured.

## Test/Build Signals
Successful `make` produces `vsock_test`, `vsock_diag_test`, `vsock_uring_test`, and `vsock_perf`. `make clean` removes binaries, objects, and dependency files.
