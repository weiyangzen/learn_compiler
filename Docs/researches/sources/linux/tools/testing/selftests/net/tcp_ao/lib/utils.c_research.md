# Research: sources/linux/tools/testing/selftests/net/tcp_ao/lib/utils.c

## Purpose
This file contains small shared utilities for TCP-AO selftests: random buffer filling, formatted writes to sysctl/proc-style files, and wildcard IPv4/IPv6 sockaddr constants.

## Important APIs/Data Structures
- `randomize_buffer(void *buf, size_t buflen)` fills a buffer with `rand()` output, including a partial trailing word.
- `test_echo(const char *fname, bool append, const char *fmt, ...)` writes a formatted string to a file, optionally appending, and returns `0` only when the full message was written.
- `addr_any6` and `addr_any4` are zero-address sockaddr constants for IPv6 and IPv4.

## Control Flow
`randomize_buffer()` exits early for zero length, writes integer words first, and handles leftovers by copying the low bytes from one more random integer. `test_echo()` opens the target path, formats the varargs string through the harness `test_snprintf()` helper, writes it with `fwrite()`, and cleans up the allocated message before returning.

## Dependencies
The file depends on `aolib.h` for declarations, `test_snprintf()`, errno handling expectations, and socket address type context. It uses libc `rand()`, `memcpy()`, `fopen()`, `fwrite()`, and stdarg APIs.

## Integration Points
`randomize_buffer()` is used by the socket data path in `lib/sock.c` to generate payloads for echo verification. `test_echo()` is a general harness helper for writing procfs/sysfs control files from TCP-AO tests. The wildcard address constants support key setup and address matching cases.

## Risks
The random data is not cryptographic and depends on the harness seed; that is appropriate for payload variation but not for key generation. The expression `buf + buflen - leftover` relies on compiler support for pointer arithmetic on `void *`, which is accepted by GCC in this selftest environment. `test_echo()` treats short writes as failure but does not preserve detailed write errno after `fclose()`.

## Test/Build Signals
The build signal is straightforward compilation with `aolib.h`. Runtime signals are indirect: echo tests should not report payload mismatches, and any `test_echo()` caller should observe the intended sysctl/proc setting.
