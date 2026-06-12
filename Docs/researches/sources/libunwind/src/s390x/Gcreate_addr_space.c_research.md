# Research: sources/libunwind/src/s390x/Gcreate_addr_space.c

## Purpose
Allocates an S390X remote address-space object. The backend enforces big-endian byte order because that is the supported execution model here.

## Important APIs/Data Structures
Main API is `unw_create_addr_space(unw_accessors_t *a, int byte_order)`. Important structure is the heap-allocated `struct unw_addr_space` with its copied accessor table.

## Control Flow
Returns `NULL` for local-only builds. Otherwise rejects any nondefault byte order other than `UNW_BIG_ENDIAN`, allocates and zeroes the object, copies the accessor table, and returns it.

## Dependencies
Depends on `<stdlib.h>` and `unwind_i.h`.

## Integration Points
Used when callers want remote or synthetic S390X unwinding via custom accessors.

## Risks
Main risk is hard-coded endianness policy; alternative execution modes would require code changes here.

## Test/Build Signals
Build signal is straightforward compile-time gating. Runtime signal is successful remote unwinding on big-endian S390X targets.
