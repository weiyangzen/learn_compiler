# Research: sources/libunwind/src/x86_64/Gcreate_addr_space.c

## Purpose
This `x86_64` architecture source provides the exported unwind behavior for `Gcreate_addr_space.c`. It is part of the target-dependent layer that adapts libunwind's cursor, register, or stepping logic to `x86_64`.

## Important APIs/Data Structures
Exports/labels: `unw_create_addr_space`. Direct includes: `stdlib.h`, and `unwind_i.h`. Notable macros: `__LITTLE_ENDIAN`. Key data structures visible here: `unw_addr_space_t`.

## Control Flow
The function validates configuration inputs, allocates or zeroes target state, and initializes architecture-specific fields before returning the new address-space object.

## Dependencies
Source-level dependencies are `stdlib.h`, and `unwind_i.h`. It also depends on core libunwind cursor and accessor APIs. Heap allocation is used when constructing remote address-space objects.

## Integration Points
Downstream callers bind to `unw_create_addr_space`. Build flags select whether the translation unit participates in local-only or full local/remote builds.

## Risks
Allocation failure is handled, but remote unwinding callers still need to cope with a null address-space object.

## Test/Build Signals
Conditional compilation around `UNW_LOCAL_ONLY` indicates this file is exercised through local-backend build variants.
