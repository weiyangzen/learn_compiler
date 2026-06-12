# Research: sources/gcc/libgo/misc/cgo/testcarchive/testdata/main2.c

## Purpose
This c-archive harness stress-tests signal handling, alternate stack use, SIGPIPE behavior, and a C-thread SIGSEGV path before and after Go startup.

## Important APIs/Data Structures
Important pieces include `die`, `recur`, `pipeHandler`, `ioHandler`, `callWithVarargs`, `segvHandler`, the constructor `init`, and imported Go functions from `libgo2.h` such as `RunGoroutines`, `Segv`, and related helpers.

## Control Flow
It installs early signal handlers in a constructor, consumes stack in both normal and signal contexts, sets up a `jmp_buf` for recovering from a SIGSEGV on a C thread, and then drives Go code to provoke signals while checking that handlers run on appropriate stacks and that SIGPIPE/SIGIO behavior matches expectations.

## Dependencies
It depends on POSIX signals, threads, varargs ABI correctness, and the archive-generated Go library in `libgo2.h`.

## Integration Points
This file validates one of the hardest archive-mode integration areas: coexistence of Go runtime signal handling with preinstalled C handlers and C-thread faults.

## Risks
The test is intentionally timing- and ABI-sensitive. Signal-handler stack usage, `longjmp` from a signal handler, and constructor ordering all make it a high-value but high-fragility fixture.

## Test/Build Signals
The main signal is successful `-buildmode=c-archive` linkage followed by the expected `PASS` or error-path behavior in the companion C harness.
