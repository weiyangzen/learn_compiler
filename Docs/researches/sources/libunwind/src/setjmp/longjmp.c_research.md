# Research: sources/libunwind/src/setjmp/longjmp.c

## Purpose
This setjmp-family source adapts standard `setjmp`/`longjmp` semantics to libunwind's stack-walking and resume machinery.

## Important APIs/Data Structures
Exports/labels: `_longjmp`, and `longjmp`. Direct includes: `assert.h`, `libunwind.h`, `setjmp.h`, `signal.h`, `stdlib.h`, `jmpbuf.h`, and `setjmp_i.h`. Notable macros: `UNW_LOCAL_ONLY`, `_longjmp`, `longjmp`, `STRINGIFY1`, and `STRINGIFY`.

## Control Flow
The function searches for the saved jump target with libunwind cursors, prepares the desired return value and signal-mask state, and resumes execution through the target-specific continuation path.

## Dependencies
Source-level dependencies are `assert.h`, `libunwind.h`, `setjmp.h`, `signal.h`, `stdlib.h`, `jmpbuf.h`, and `setjmp_i.h`. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `_longjmp`, and `longjmp`. Resume paths hand control back to the target resume backend once the cursor has been positioned. Build flags select whether the translation unit participates in local-only or full local/remote builds.

## Risks
Some exceptional states deliberately abort, so misuse can terminate the process rather than report a recoverable error. Jump-buffer layout assumptions are platform-sensitive and can break if compiler or libc conventions change.

## Test/Build Signals
Conditional compilation around `UNW_LOCAL_ONLY` indicates this file is exercised through local-backend build variants.
