# Research: sources/gcc/libstdc++-v3/libsupc++/dyncast.cc

## Purpose
Implements the ABI entry point `__dynamic_cast`, translating vtable metadata and RTTI search results into the final pointer adjustment or failure result for `dynamic_cast`.

## Important APIs/Data Structures
Key exported or locally significant symbols are __dynamic_cast. Visible dependencies include "tinfo.h". The important data structures are RTTI node subclasses from `tinfo.h` and `cxxabi.h`, which encode class, pointer, function, fundamental, or enum type relationships for matching and pointer adjustment.

## Control Flow
The routine validates `src_ptr`, reads the vtable prefix to find the complete object and its RTTI, rejects construction-phase cases where the whole-object vtable type disagrees, then tries a fast exact-object success check before delegating the hierarchy walk to `__do_dyncast`. It post-processes the result to distinguish valid public upcasts, cross-casts, downcasts, and invalid non-public paths.

## Dependencies
Direct includes are "tinfo.h". RTTI implementation files are tightly coupled to `tinfo.h` and the ABI RTTI class declarations in `cxxabi.h`.

## Integration Points
This file participates in the RTTI subsystem used by `dynamic_cast`, `typeid`, catch matching, and exception-specification checks.

## Risks
Dynamic-cast correctness depends on exact vtable-prefix layout and access-path bookkeeping. Subtle bugs can turn into incorrect cross-cast success, null where a cast should succeed, or invalid pointer adjustment on partially constructed objects.

## Test/Build Signals
Coverage should include successful upcasts, downcasts, cross-casts, null input, inaccessible or ambiguous bases, and casts attempted during construction or destruction where the whole-object type is unstable.
