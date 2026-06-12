# Research: sources/gcc/libgo/misc/cgo/testcarchive/testdata/main5.c

## Purpose
This harness checks that non-Go signals are forwarded correctly when Go code is linked as a c-archive.

## Important APIs/Data Structures
The program uses `Noop` from `libgo2.h`, standard C I/O, `select`, `pipe`, and an intentionally null pointer `nilp` to trigger different signal scenarios based on a numeric command-line argument.

## Control Flow
After a small Go call to ensure the runtime is present, `main` selects one of several scenarios: a deliberate segfault, waiting for an external signal, or provoking SIGPIPE via a broken pipe. The surrounding shell test drives the exact signal injection and expected exit behavior.

## Dependencies
It depends on the archive-generated Go library plus ordinary Unix process/signal APIs.

## Integration Points
This file is a harness rather than a full self-checking program; external test scripts observe its stderr/stdout and process termination behavior.

## Risks
Because some scenarios deliberately crash or block awaiting a signal, failures can manifest as hangs or abnormal terminations rather than clean assertions. The surrounding test runner must coordinate them correctly.

## Test/Build Signals
The main signal is successful `-buildmode=c-archive` linkage followed by the expected `PASS` or error-path behavior in the companion C harness.
