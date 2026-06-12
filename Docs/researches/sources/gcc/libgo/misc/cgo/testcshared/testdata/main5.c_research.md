# Research: sources/gcc/libgo/misc/cgo/testcshared/testdata/main5.c

## Purpose
This harness checks that a non-Go C signal handler still works correctly when a c-shared library registers and later unregisters Go interest in the same signal.

## Important APIs/Data Structures
It uses a local `sigioSeen` flag, installs a C `ioHandler`, dynamically loads the shared library, and resolves `CatchSIGIO`, `SawSIGIO`, and `ResetSIGIO` with `dlsym`.

## Control Flow
The program first proves raw `SIGIO` goes to the C handler, then asks the Go side to catch SIGIO, raises the signal again and checks that only Go saw it, then calls `ResetSIGIO`, raises the signal once more, and waits for the C handler to see it again before printing `PASS`.

## Dependencies
It depends on POSIX signals, `dlfcn`, and the shared library exporting the expected control/query functions.

## Integration Points
This is the c-shared analogue of the c-archive `os/signal.Notify`/`Reset` harness and focuses on signal ownership transitions with a foreign host process.

## Risks
It is timing-sensitive and depends on signal-routing policy that varies across platforms and loaders. Any mismatch in when Go installs or removes handlers will show up as surprising double-delivery or missed delivery.

## Test/Build Signals
The main signal is successful `-buildmode=c-shared` loading or symbol lookup plus the expected `PASS`/stderr checks in the C driver.
