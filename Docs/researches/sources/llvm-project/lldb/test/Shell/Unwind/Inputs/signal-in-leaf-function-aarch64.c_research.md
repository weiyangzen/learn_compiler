# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/signal-in-leaf-function-aarch64.c

## Purpose
AArch64 signal/unwind fixture where a naked leaf function raises an illegal-instruction signal.

## Important APIs/Data Structures
Defines naked `signal_generating_add(int,int)` using inline assembly with `add`, `udf #0xdead`, and `ret`; a `SIGILL` handler exits; `main` installs the handler.

## Control Flow
`main` installs `sigill_handler` and calls the naked function. The invalid instruction triggers SIGILL, allowing parent tests to inspect signal handling or unwinding at a leaf frame.

## Dependencies
Depends on AArch64 assembly syntax, `<signal.h>`, `<unistd.h>`, and parent build/run support for signals.

## Integration Points
Feeds LLDB tests around signal frames, leaf functions, and AArch64 unwinding.

## Risks
Architecture, OS signal semantics, and naked function codegen are all target-specific. Running on the wrong platform invalidates the fixture.

## Test/Build Signals
No local RUN lines; parent tests build and drive the signal scenario.
