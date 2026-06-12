# Research: sources/gcc/libstdc++-v3/libsupc++/tinfo.h

## Purpose
Declares the internal RTTI helper structures and traversal result records shared across the `type_info` implementation files, including `vtable_prefix`, pointer adjustment helpers, and cast-state structs.

## Important APIs/Data Structures
Key exported or locally significant symbols are adjust_pointer, convert_to_base, contained_p, public_p, virtual_p, contained_public_p, contained_nonpublic_p, contained_nonvirtual_p, and 1 more. Visible dependencies include "typeinfo", <cstddef>, <cxxabi.h>. Important internal structures are `vtable_prefix`, `__class_type_info::__upcast_result`, and `__class_type_info::__dyncast_result`, plus helpers such as `adjust_pointer` and `convert_to_base`.

## Control Flow
This header provides shared inline helpers instead of one linear algorithm. The rest of the RTTI implementation composes those helpers when traversing vtable prefixes and computing access-path metadata.

## Dependencies
Direct includes are "typeinfo", <cstddef>, <cxxabi.h>. RTTI implementation files are tightly coupled to `tinfo.h` and the ABI RTTI class declarations in `cxxabi.h`.

## Integration Points
This header integrates all RTTI implementation files and the `__dynamic_cast` entry point by giving them one shared definition of object layout and traversal result records.

## Risks
These files are ABI- and correctness-sensitive because they encode type relationships used by `dynamic_cast` and catch matching. Bugs often surface only in multiple-inheritance, cv-qualification, or partially constructed-object edge cases.

## Test/Build Signals
Confidence comes from RTTI and exception tests that exercise `dynamic_cast`, `typeid`, and catch matching across inheritance shapes, pointer categories, and cv-qualified or pointer-to-member cases.
