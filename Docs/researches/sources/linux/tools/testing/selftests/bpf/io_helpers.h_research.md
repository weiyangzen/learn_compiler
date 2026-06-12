# Research: sources/linux/tools/testing/selftests/bpf/io_helpers.h

## Purpose
Declares the timed read helper for BPF selftests.

## Important APIs/data structures
Declares `read_with_timeout()`.

## Control flow
Header only; implementation is in `io_helpers.c`.

## Dependencies
Includes `unistd.h` for `size_t`/read-related declarations.

## Integration points
Lightweight public interface for bounded read operations in tests.

## Risks
Callers need to understand the implementation's timeout/error return convention.

## Test/build signals
Compile/link success with `io_helpers.c`.
