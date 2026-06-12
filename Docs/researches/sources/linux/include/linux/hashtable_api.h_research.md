# Research: sources/linux/include/linux/hashtable_api.h

## Purpose
This compatibility header exposes the standard kernel hashtable API by including `linux/hashtable.h`.

## Important APIs/Data Structures
It does not define new types or functions; all visible API comes from `DEFINE_HASHTABLE`, `hash_add`, `hash_for_each_possible`, and related macros in `hashtable.h`.

## Control Flow
Including this file is equivalent to including `linux/hashtable.h`; preprocessing immediately pulls in the real implementation.

## Dependencies
The only dependency is `linux/hashtable.h`.

## Integration Points
Source files that include `hashtable_api.h` receive the normal static hashtable helpers, likely for naming compatibility with code that expects this wrapper.

## Risks
Because it is only a wrapper, any API or behavior assumptions are inherited from `hashtable.h`. Divergence would occur only if callers expect this file to provide a separate abstraction, which it does not.

## Test/Build Signals
Build signals are simple include compatibility and successful compilation of users. Behavioral test signals are the same as for `hashtable.h`.
