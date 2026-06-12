# Research: sources/linux/tools/testing/vsock/util.h

## Purpose
This header defines the shared vsock selftest utility interface, test runner types, and transport bitmasks. It is the public contract implemented by `util.c`.

## Important APIs/Data Structures
Important definitions include `KNOWN_TRANSPORTS`, `enum transport`, `transport_ksyms`, `TRANSPORTS_G2H`, `TRANSPORTS_H2G`, `TRANSPORTS_LOCAL`, `enum test_mode`, `DEFAULT_PEER_PORT`, `struct test_opts`, and `struct test_case`. It declares all common socket, runner, iovec, hash, setsockopt, zerocopy, linger, and transport helper functions.

## Control Flow
There is no runtime control flow, but macro expansion builds transport bit constants and symbol-name arrays at compile time using `__COUNTER__`. Static assertions check array size and bit capacity.

## Dependencies
The header depends on Linux utility headers (`bitops.h`, `kernel.h`, `vm_sockets.h`) and POSIX socket types. Callers using `struct iovec` and `struct timeval` rely on included transitive declarations from their source files or system headers.

## Integration Points
All vsock test binaries include this header directly or indirectly. It standardizes command-line option storage, per-test callback shape, and transport capability checks.

## Risks
The `__COUNTER__` transport enum pattern is compact but sensitive to macro changes. Transport symbol names must match `/proc/kallsyms` entries for `get_transports()` to work. Test arrays must end with a `{}` sentinel for `run_tests()` and `list_tests()`.

## Test/Build Signals
Compile-time static assertions are the first signal. Runtime signals come from successful test dispatch, socket helper operation, and correct transport detection on systems exposing kallsyms.
