# Research: sources/libunwind/src/setjmp/setjmp_i.h

## Purpose
This setjmp-family source adapts standard `setjmp`/`longjmp` semantics to libunwind's stack-walking and resume machinery.

## Important APIs/Data Structures
Exports/labels: `bsp_match`, and `resume_restores_sigmask`. Direct includes: `libunwind_i.h`, and `tdep-ia64/rse.h`.

## Control Flow
Control flow is helper-oriented: small inline checks decide whether a cursor matches a saved jump target and whether resume can restore signal state on this platform.

## Dependencies
Source-level dependencies are `libunwind_i.h`, and `tdep-ia64/rse.h`. It also depends on core libunwind cursor and accessor APIs. OS ABI structures and signal machinery are part of the contract.

## Integration Points
Downstream callers bind to `bsp_match`, and `resume_restores_sigmask`. Resume paths hand control back to the target resume backend once the cursor has been positioned. Signal and context structures tie the code to kernel or libc ABI layouts.

## Risks
Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly. Several paths collapse detailed backend errors into stop conditions, which can hide unwind metadata bugs. Some exceptional states deliberately abort, so misuse can terminate the process rather than report a recoverable error. Jump-buffer layout assumptions are platform-sensitive and can break if compiler or libc conventions change.

## Test/Build Signals
There are no inline tests here; confidence comes from successful compilation and from higher-level unwind/setjmp/exception tests reaching this backend.
