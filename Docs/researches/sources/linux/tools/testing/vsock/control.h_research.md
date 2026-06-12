# Research: sources/linux/tools/testing/vsock/control.h

## Purpose
This header declares the line-oriented TCP control channel used by vsock tests. It exposes the synchronization API shared by test drivers, zerocopy tests, diagnostic tests, and io_uring tests.

## Important APIs/Data Structures
Declared functions are `control_init()`, `control_cleanup()`, `control_writeln()`, `control_readln()`, `control_readulong()`, `control_expectln()`, `control_cmpln()`, and `control_writeulong()`. It includes `<stdbool.h>` for mode and comparison flags.

## Control Flow
There is no runtime control flow in the header. It establishes the contract that callers initialize one connection, exchange newline-terminated strings or unsigned long values, then cleanup.

## Dependencies
The implementation behind this header depends on `control.c`, `timeout.c`, and `util.c`. Any file including it must link those objects when using the declared functions.

## Integration Points
The header is included by `util.c`, `vsock_test.c`, `vsock_diag_test.c`, `vsock_test_zerocopy.c`, and `vsock_uring_test.c`. It is the shared coordination surface between client/server test halves.

## Risks
Because the functions are process-global in implementation, the header does not communicate that multiple independent control sockets are unsupported. Callers must remember that `control_readln()` returns allocated memory.

## Test/Build Signals
Build success confirms declarations match `control.c`. Runtime signal is successful control socket synchronization and no line mismatch failures.
