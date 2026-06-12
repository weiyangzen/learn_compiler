# Research: sources/gcc/libgo/misc/cgo/testcarchive/testdata/main3.c

## Purpose
This harness verifies `os/signal.Notify` and `os/signal.Reset` behavior when Go is linked as a c-archive.

## Important APIs/Data Structures
The important items are the constructor `init`, C handlers `pipeHandler` and `ioHandler`, thread helper `provokeSIGPIPE`, and Go exports `ProvokeSIGPIPE`, `CatchSIGIO`, `SawSIGIO`, and `ResetSIGIO` from `libgo3.h`.

## Control Flow
A constructor installs a SIGPIPE handler before Go starts. `main` checks that Go runtime handling suppresses the preinstalled SIGPIPE path on both the main thread and a spawned pthread, then installs a SIGIO handler, confirms raw SIGIO reaches C before Go registers interest, confirms it reaches Go after `CatchSIGIO`, and finally confirms `ResetSIGIO` hands delivery back to the C handler.

## Dependencies
It depends on POSIX signals, pthreads, and archive-generated Go exports.

## Integration Points
This file is the c-archive analogue of a similar c-shared signal-routing test and checks that Go runtime signal ownership can coexist with preexisting C handlers.

## Risks
Signal ordering and delivery are timing-sensitive, especially when multiple runtimes want to intercept the same signal. Constructor priority and per-thread behavior also matter here.

## Test/Build Signals
The main signal is successful `-buildmode=c-archive` linkage followed by the expected `PASS` or error-path behavior in the companion C harness.
