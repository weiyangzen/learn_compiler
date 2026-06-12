# Research: sources/linux/tools/testing/selftests/arm64/bti/start.S

## Purpose
This assembly file provides the freestanding entry point for the BTI test binaries.

## Important APIs/Data Structures
It defines `_start` using `startfn`, moves the initial stack pointer into `x0`, branches to `start`, and emits the AArch64 feature property note.

## Control Flow
Process startup enters `_start`; `_start` passes the initial process stack to `start()` in `test.c`, which then parses arguments, environment, and auxv manually.

## Dependencies
It depends on `assembler.h` and the `start(int *argcp)` symbol defined by `test.c`.

## Integration Points
Linked into both `btitest` and `nobtitest` by the BTI Makefile.

## Risks
The freestanding binary has no libc startup code, so this entry path must provide exactly what `test.c` expects. Any stack ABI mismatch breaks auxv parsing.

## Test/Build Signals
Link success requires `start`. Runtime TAP output beginning with `TAP version 13` confirms this entry path reached `test.c`.
