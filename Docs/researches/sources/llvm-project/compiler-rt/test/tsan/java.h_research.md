# Research: sources/llvm-project/compiler-rt/test/tsan/java.h

## Purpose
Declares the local ThreadSanitizer Java-interface surface used by the Java runtime regression tests in this subset.

## Important APIs/Data Structures
- Important runtime APIs exercised: `__tsan`, `free`, `read`, `write`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
The core path is built around calls to `__tsan`, `free`, `read`, `write`.

## Dependencies
- local include(s): `test.h`
- ThreadSanitizer public interface hooks

## Integration Points
- Integration is through the compiler-rt TSan lit suite: the source is compiled with TSan instrumentation and observed through process output/exit status.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- This file has no explicit lit directives in its own body; its signal comes from consumers or the surrounding lit configuration.
