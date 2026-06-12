# Research: sources/gcc/libstdc++-v3/config/os/bsd/darwin/os_defines.h

## Purpose
Applies Darwin-wide threading, weak-symbol, and low-level I/O configuration macros.

## Important APIs/Data Structures
- Defines `_GLIBCXX_GTHREAD_USE_WEAK 0`, `_GLIBCXX_WEAK_DEFINITION`, deployment-target-gated `_GTHREAD_USE_RECURSIVE_MUTEX_INIT_FUNC`, `_GLIBCXX_USE_NANOSLEEP`, `_GLIBCXX_USE_SCHED_YIELD`, `_GLIBCXX_USE_WEAK_REF 0`, and `_GLIBCXX_MAX_READ_SIZE`.

## Control Flow
- No runtime logic; preprocessor policy only.

## Dependencies
- Depends on Darwin deployment-target macros and libSystem/pthread behavior.

## Integration Points
- Affects broader library ABI and runtime behavior beyond locale code.

## Risks
- Deployment-target conditionals and weak-symbol assumptions are easy to regress.

## Test/Build Signals
- Build verification should include thread and I/O coverage, not just locale tests.
