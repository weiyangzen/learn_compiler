# Research: sources/gcc/libstdc++-v3/libsupc++/class_type_info.cc

## Purpose
Implements the base `__class_type_info` algorithms that RTTI uses for catch matching, upcasting, and dynamic-cast traversal across class hierarchies.

## Important APIs/Data Structures
Key exported or locally significant symbols are __class_type_info, __do_catch, __do_upcast, __do_find_public_src, __do_dyncast. Visible dependencies include "tinfo.h". The important data structures are RTTI node subclasses from `tinfo.h` and `cxxabi.h`, which encode class, pointer, function, fundamental, or enum type relationships for matching and pointer adjustment.

## Control Flow
Catch matching starts by checking exact-type equality, rejects impossible outer-pointer forms, and otherwise asks the thrown type to upcast itself. Upcast and dyncast helpers record discovered paths in result objects and only succeed when the path is public.

## Dependencies
Direct includes are "tinfo.h". RTTI implementation files are tightly coupled to `tinfo.h` and the ABI RTTI class declarations in `cxxabi.h`.

## Integration Points
This file participates in the RTTI subsystem used by `dynamic_cast`, `typeid`, catch matching, and exception-specification checks.

## Risks
These files are ABI- and correctness-sensitive because they encode type relationships used by `dynamic_cast` and catch matching. Bugs often surface only in multiple-inheritance, cv-qualification, or partially constructed-object edge cases.

## Test/Build Signals
Confidence comes from RTTI and exception tests that exercise `dynamic_cast`, `typeid`, and catch matching across inheritance shapes, pointer categories, and cv-qualified or pointer-to-member cases.
