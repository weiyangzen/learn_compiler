# Research: sources/gcc/libgfortran/intrinsics/abort.c

## Purpose
This file implements the Fortran `ABORT` intrinsic as a thin runtime wrapper.

## Important APIs/Data Structures
The only exported entry point is `PREFIX(abort)`. It delegates directly to the runtime helper `sys_abort()`.

## Control Flow
Control flow is trivial: the intrinsic entry point is called, and it immediately invokes `sys_abort`. There is no argument handling, status translation, or cleanup logic here.

## Dependencies
It depends on `libgfortran.h` for symbol decoration and the declaration of `sys_abort`.

## Integration Points
The front end lowers the Fortran intrinsic to this symbol. The actual process termination policy lives in `sys_abort`, not in this file.

## Risks
Almost all behavior is outsourced, so the main risk is ABI mismatch with `sys_abort` or target-specific termination semantics differing from user expectations. There is no local buffering or unit flush step.

## Test/Build Signals
Build success is simply successful linkage against `sys_abort`. Runtime tests would need harness support because the intrinsic intentionally terminates the process.
