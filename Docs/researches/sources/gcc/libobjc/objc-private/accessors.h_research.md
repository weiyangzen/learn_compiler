# Research: sources/gcc/libobjc/objc-private/accessors.h

## Purpose
`objc-private/accessors.h` is the private startup declaration for the runtime's accessor subsystem. It exists so bootstrap code can initialize accessor-related support without exposing the symbol as part of the public headers.

## Important APIs/Data Structures
The header declares one function, `__objc_accessors_init(void)`. It defines no data structures and intentionally keeps the surface area minimal.

## Control Flow
There is no executable control flow in the header itself. Its only semantic role is to let another runtime source call the initializer at startup.

## Dependencies
The file is self-contained apart from its include guard. It assumes that an implementation of `__objc_accessors_init` is linked from elsewhere in the runtime.

## Integration Points
`init.c` includes this header and calls `__objc_accessors_init()` during first-time runtime initialization. That makes this header part of the startup dependency graph even though the implementation is outside the listed subset.

## Risks
The main risk is interface drift: because the header is tiny and private, callers may assume the subsystem is always available while the implementation evolves elsewhere. Missing or mismatched implementations will surface only at link or runtime bootstrap time.

## Test/Build Signals
A healthy build resolves `__objc_accessors_init` and lets `init.c` call it during first module load. There are no direct runtime signals in this file beyond successful inclusion and linkage.
