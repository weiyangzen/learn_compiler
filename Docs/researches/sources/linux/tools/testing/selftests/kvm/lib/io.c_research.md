# Research: sources/linux/tools/testing/selftests/kvm/lib/io.c

## Purpose
This file provides checked `read()` and `write()` wrappers for KVM selftests. They retry transient interruptions and short transfers while converting unexpected I/O behavior into assertion failures.

## Important APIs/data structures
The exported APIs are `test_write(int fd, const void *buf, size_t count)` and `test_read(int fd, void *buf, size_t count)`. Both preserve POSIX-like return types but return only after the full requested count has been transferred or the test fails.

## Control flow
Each function tracks transferred bytes and remaining length. On `EAGAIN` or `EINTR`, it retries. On zero return, it treats EOF/no-progress as an unexpected failure. On positive return, it advances the buffer pointer and continues until the requested byte count is satisfied.

## Dependencies
The code depends on `test_util.h` for `TEST_ASSERT` and `TEST_FAIL`, and on standard `read()`/`write()` errno semantics.

## Integration points
ELF loading and other selftest helpers use these wrappers when exact-sized reads or writes are required. This keeps partial I/O handling out of higher-level code.

## Risks
For nonblocking descriptors that repeatedly return `EAGAIN`, these functions spin without backoff. They require callers to ensure enough readable data exists when using `test_read()`.

## Test/build signals
Build is straightforward libc/POSIX. Runtime failure messages identify unexpected errno, EOF, or impossible negative/zero progress conditions.
