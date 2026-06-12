# Research: sources/gcc/libstdc++-v3/libsupc++/tinfo2.cc

## Purpose
Provides the out-of-line `std::type_info::before` ordering operation when type-info comparison is not emitted inline.

## Important APIs/Data Structures
Key exported or locally significant symbols are type_info::before. Visible dependencies include <cstddef>, "tinfo.h". The important data structures are RTTI node subclasses from `tinfo.h` and `cxxabi.h`, which encode class, pointer, function, fundamental, or enum type relationships for matching and pointer adjustment.

## Control Flow
The ordering operation compares type names either by pointer ordering for merged names or by lexical string comparison, with special handling for the internal pointer-type name prefix.

## Dependencies
Direct includes are <cstddef>, "tinfo.h". RTTI implementation files are tightly coupled to `tinfo.h` and the ABI RTTI class declarations in `cxxabi.h`.

## Integration Points
This file participates in the RTTI subsystem used by `dynamic_cast`, `typeid`, catch matching, and exception-specification checks.

## Risks
These files are ABI- and correctness-sensitive because they encode type relationships used by `dynamic_cast` and catch matching. Bugs often surface only in multiple-inheritance, cv-qualification, or partially constructed-object edge cases.

## Test/Build Signals
Confidence comes from RTTI and exception tests that exercise `dynamic_cast`, `typeid`, and catch matching across inheritance shapes, pointer categories, and cv-qualified or pointer-to-member cases.
