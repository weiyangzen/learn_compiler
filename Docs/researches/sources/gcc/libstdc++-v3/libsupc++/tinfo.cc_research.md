# Research: sources/gcc/libstdc++-v3/libsupc++/tinfo.cc

## Purpose
Provides out-of-line `std::type_info` operations such as the destructor, equality, and default catch/upcast behavior for non-class RTTI nodes.

## Important APIs/Data Structures
Key exported or locally significant symbols are type_info::__equal. Visible dependencies include <bits/c++config.h>, <cstddef>, "tinfo.h". The important data structures are RTTI node subclasses from `tinfo.h` and `cxxabi.h`, which encode class, pointer, function, fundamental, or enum type relationships for matching and pointer adjustment.

## Control Flow
The file defines empty default predicates, equality, catch, and upcast behavior for plain `std::type_info`. Equality can either compare merged names directly or fall back to string comparison depending on ABI configuration macros.

## Dependencies
Direct includes are <bits/c++config.h>, <cstddef>, "tinfo.h". RTTI implementation files are tightly coupled to `tinfo.h` and the ABI RTTI class declarations in `cxxabi.h`.

## Integration Points
This file participates in the RTTI subsystem used by `dynamic_cast`, `typeid`, catch matching, and exception-specification checks.

## Risks
These files are ABI- and correctness-sensitive because they encode type relationships used by `dynamic_cast` and catch matching. Bugs often surface only in multiple-inheritance, cv-qualification, or partially constructed-object edge cases.

## Test/Build Signals
Confidence comes from RTTI and exception tests that exercise `dynamic_cast`, `typeid`, and catch matching across inheritance shapes, pointer categories, and cv-qualified or pointer-to-member cases.
