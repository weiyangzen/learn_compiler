# Research: sources/gcc/libstdc++-v3/libsupc++/pbase_type_info.cc

## Purpose
Implements common catch-matching rules for pointer-like RTTI nodes, including cv-qualification checks, function qualifier checks, and special handling for `nullptr_t`.

## Important APIs/Data Structures
Key exported or locally significant symbols are __pbase_type_info, __do_catch. Visible dependencies include "tinfo.h". The important data structures are RTTI node subclasses from `tinfo.h` and `cxxabi.h`, which encode class, pointer, function, fundamental, or enum type relationships for matching and pointer adjustment.

## Control Flow
Catch matching first handles exact-type equality, then special-cases `nullptr_t`, rejects impossible pointer-category or cv-qualification conversions, normalizes function qualifiers, and finally delegates the remaining recursive comparison to `__pointer_catch`.

## Dependencies
Direct includes are "tinfo.h". RTTI implementation files are tightly coupled to `tinfo.h` and the ABI RTTI class declarations in `cxxabi.h`.

## Integration Points
This file participates in the RTTI subsystem used by `dynamic_cast`, `typeid`, catch matching, and exception-specification checks.

## Risks
These files are ABI- and correctness-sensitive because they encode type relationships used by `dynamic_cast` and catch matching. Bugs often surface only in multiple-inheritance, cv-qualification, or partially constructed-object edge cases.

## Test/Build Signals
Confidence comes from RTTI and exception tests that exercise `dynamic_cast`, `typeid`, and catch matching across inheritance shapes, pointer categories, and cv-qualified or pointer-to-member cases.
