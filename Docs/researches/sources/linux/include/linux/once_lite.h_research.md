# Research: sources/linux/include/linux/once_lite.h

## Purpose
Defines lightweight once-only macros that rely on a static boolean and `READ_ONCE`/`WRITE_ONCE` style publication.

## Important APIs/data structures
The main macro is `DO_ONCE_LITE`, with helper machinery for declaring per-call-site state and invoking a function only when the state has not yet been marked done.

## Control flow
The generated code reads a static done flag, executes the target operation on the first observed false state, then writes done so later callers skip it.

## Dependencies
Depends on compiler support for statement expressions/macros and Linux once/read-write primitives included by users.

## Integration points
Integrates simple one-time call-site behavior into headers or paths that do not need heavier static-key infrastructure.

## Risks
This lightweight form is not a full serialization primitive for complex initialization; racing callers may need the stronger `once.h` mechanisms depending on the implementation configuration.

## Test/build signals
Build signals are macro compile coverage at call sites. Runtime signals are first-call execution followed by skipped later calls in simple paths.
