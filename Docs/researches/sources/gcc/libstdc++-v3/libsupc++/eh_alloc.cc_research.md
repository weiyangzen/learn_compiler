# Research: sources/gcc/libstdc++-v3/libsupc++/eh_alloc.cc

## Purpose
Owns allocation and reclamation of primary and dependent exception objects, including the emergency buffer path used when normal heap allocation fails during throw processing.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_refcounted_exception, __cxa_dependent_exception, __cxa_allocate_exception, __cxa_free_exception, __cxa_allocate_dependent_exception, __cxa_free_dependent_exception. Visible dependencies include <exception>, <new>, <cstdlib>, <climits>, <bits/stl_function.h>, "unwind-cxx.h", <string_view>, <cstring>, and 1 more, with important configuration macros such as _GNU_SOURCE, EMERGENCY_OBJ_SIZE, EMERGENCY_OBJ_COUNT, MAX_OBJ_COUNT, USE_POOL.

## Control Flow
The file builds an emergency allocation strategy around object-size classes and free lists. Normal paths try heap allocation first; on failure or recursion-sensitive cases they fall back to pre-reserved memory. Matching free paths inspect header type and size class to decide whether to return storage to the emergency pool or to the general allocator.

## Dependencies
Direct includes are <exception>, <new>, <cstdlib>, <climits>, <bits/stl_function.h>, "unwind-cxx.h", <string_view>, <cstring>, and 1 more. Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file is exposed to low-memory and reentrant-failure scenarios. Bugs here can deadlock the throw path, leak emergency storage, or corrupt exception headers during the most failure-prone runtime state.

## Test/Build Signals
Useful signals are throw-heavy tests under memory pressure, dependent-exception creation through `exception_ptr`, and stress cases that force the emergency buffer path.
