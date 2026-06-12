# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/skc_to_unix_sock.c

## Purpose
This test validates conversion from a generic socket common pointer to a Unix socket using the BPF helper path covered by the companion BPF program. It triggers a Unix listen event and checks that BPF extracted the abstract socket path.

## Important APIs/data structures
The test uses `test_skc_to_unix_sock` skeleton fields `rodata->my_pid` and `bss->path`, a Unix `sockaddr_un`, and the abstract socket name `@skc_to_unix_sock` represented by a leading NUL in `sun_path`.

## Control flow
`test_skc_to_unix_sock()` opens the skeleton, sets the current PID in rodata, loads and attaches it, creates an `AF_UNIX` stream socket, binds it to the abstract address, and listens. The listen operation triggers the BPF program, after which the test compares the BPF-populated path with the expected string.

## Dependencies
Dependencies include Unix domain sockets, generated skeleton support, BPF tracing/attachment points used by the BPF program, and selftest assertion helpers.

## Integration points
The user-space harness supplies the PID filter and generates the Unix listen event. The BPF program records socket metadata in BSS for user-space verification.

## Risks
Path comparison is sensitive to abstract socket encoding: user space writes a leading NUL but compares the printable path string without the `@` translation being performed by the kernel. Missing attach support or failure to filter by PID can cause false results.

## Test/build signals
Passing requires skeleton open/load/attach, successful Unix socket bind/listen, and `strcmp(skel->bss->path, sock_path) == 0`.
