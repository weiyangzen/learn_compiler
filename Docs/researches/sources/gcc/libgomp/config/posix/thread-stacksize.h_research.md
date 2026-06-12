# Research: sources/gcc/libgomp/config/posix/thread-stacksize.h

## Purpose
Defines the default worker-thread stack-size policy for the generic POSIX backend.

## Important APIs/Data Structures
- `GOMP_DEFAULT_STACKSIZE` is defined as `0`.

## Control Flow
- No runtime logic; the macro value tells the runtime to use the system default stack size.

## Dependencies
- None.

## Integration Points
- Consumed by thread-creation code elsewhere in libgomp when no explicit stack size is requested.

## Risks
- Relying on the system default can be insufficient for deep recursion or large stack frames in some applications, but this file intentionally does not override it.

## Test/Build Signals
- Build signal is macro availability where thread attributes are assembled.
