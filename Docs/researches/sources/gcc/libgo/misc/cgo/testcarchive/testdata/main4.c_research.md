# Research: sources/gcc/libgo/misc/cgo/testcarchive/testdata/main4.c

## Purpose
This harness tests a foreign C thread that installs an alternate signal stack and then interacts with Go signal handling in archive mode.

## Important APIs/Data Structures
Key items include the constructor `init`, handlers `ioHandler`, workers `thread1` and `thread2`, `CSIGSTKSZ`, `stack_t`, and Go exports such as `SIGIOCount` from `libgo4.h`.

## Control Flow
A constructor installs a SIGIO handler with `SA_ONSTACK`. `thread1` sets up an alternate signal stack, sends itself SIGIO, and checks that the Go forwarding path still preserves the configured alt stack. `thread2` runs a related scenario after Go has its own signal state established. The main program coordinates these threads and checks success flags.

## Dependencies
It depends on POSIX signals, `sigaltstack`, pthreads, and the archive-generated Go library.

## Integration Points
This specifically probes the boundary where foreign threads and alternate stacks meet the Go runtime’s signal trampolines.

## Risks
Signal-stack sizing is platform sensitive, which is why AIX overrides `CSIGSTKSZ`. Any runtime change in signal forwarding or stack expectations can turn this into a crash rather than a clean failure.

## Test/Build Signals
The main signal is successful `-buildmode=c-archive` linkage followed by the expected `PASS` or error-path behavior in the companion C harness.
