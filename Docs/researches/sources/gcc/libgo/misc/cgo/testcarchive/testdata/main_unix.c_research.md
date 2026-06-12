# Research: sources/gcc/libgo/misc/cgo/testcarchive/testdata/main_unix.c

## Purpose
This helper manages SIGSEGV handler installation checks for the c-archive tests on Unix-like systems.

## Important APIs/Data Structures
The important APIs are `install_handler`, `check_handler`, the global `struct sigaction` values `sa` and `osa`, and the chaining handler `handler`.

## Control Flow
`install_handler` installs a new SIGSEGV handler while capturing the old one, verifies that the Go runtime had already installed a handler, and records the previous callback. `check_handler` later re-reads the current handler and checks that it still points at the test-installed wrapper.

## Dependencies
It depends on POSIX signal APIs and on the archive runtime having installed its own SIGSEGV handler first.

## Integration Points
This file supports the baseline c-archive harness by checking signal-handler chaining behavior around embedded Go runtime initialization.

## Risks
Signal-handler expectations differ between gccgo and gc, which is why the code special-cases `SA_ONSTACK` when `GCCGO` is absent. Such conditional assumptions must track runtime behavior closely.

## Test/Build Signals
The main signal is successful `-buildmode=c-archive` linkage followed by the expected `PASS` or error-path behavior in the companion C harness.
