# Research: sources/gcc/libstdc++-v3/libsupc++/si_class_type_info.cc

## Purpose
Implements RTTI traversal for single-inheritance class hierarchies, forwarding most work into the sole base while preserving access-path metadata.

## Important APIs/Data Structures
Key exported or locally significant symbols are __si_class_type_info, __do_find_public_src, __do_dyncast, __do_upcast. Visible dependencies include "tinfo.h". The important data structures are RTTI node subclasses from `tinfo.h` and `cxxabi.h`, which encode class, pointer, function, fundamental, or enum type relationships for matching and pointer adjustment.

## Control Flow
The single-inheritance implementation handles direct matches first, records source-object hits for dynamic-cast bookkeeping, and otherwise recurses into its sole base type while preserving the current access path.

## Dependencies
Direct includes are "tinfo.h". RTTI implementation files are tightly coupled to `tinfo.h` and the ABI RTTI class declarations in `cxxabi.h`.

## Integration Points
This file participates in the RTTI subsystem used by `dynamic_cast`, `typeid`, catch matching, and exception-specification checks.

## Risks
These files are ABI- and correctness-sensitive because they encode type relationships used by `dynamic_cast` and catch matching. Bugs often surface only in multiple-inheritance, cv-qualification, or partially constructed-object edge cases.

## Test/Build Signals
Confidence comes from RTTI and exception tests that exercise `dynamic_cast`, `typeid`, and catch matching across inheritance shapes, pointer categories, and cv-qualified or pointer-to-member cases.
