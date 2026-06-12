# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stoptheworld_fuchsia.h

## Purpose
This header defines the Fuchsia-specific suspended-thread-list stub used by the stop-the-world implementation. It exists mainly to satisfy the shared callback signature with a concrete type.

## Important APIs/Data Structures
`SuspendedThreadsListFuchsia` is a final class deriving from `SuspendedThreadsList` without adding methods or state. The header contributes no new functions.

## Control Flow
There is no runtime behavior in the header itself. The empty subclass acts as a placeholder object passed to callbacks.

## Dependencies
It depends on the shared stop-the-world header and inherits its unimplemented base methods. Any real behavior would need to come from future Fuchsia-specific extensions.

## Integration Points
`sanitizer_stoptheworld_fuchsia.cpp` instantiates this type when invoking user callbacks. It lets Fuchsia compile against the common interface without implementing register access.

## Risks
Because the subclass adds nothing, any attempt to call inherited methods will hit `UNIMPLEMENTED()`. The type is therefore only safe in code paths that treat the callback argument as opaque or ignore thread details on Fuchsia.

## Test/Build Signals
This header is validated by successful Fuchsia compilation and by callers not assuming populated thread information. There is no standalone runtime signal beyond not using unsupported methods.
