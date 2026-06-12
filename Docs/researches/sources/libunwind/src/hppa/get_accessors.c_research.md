# Research: sources/libunwind/src/hppa/get_accessors.c

## Purpose
Exposes the accessor-table retrieval API for HPPA address spaces.

## Important APIs/Data Structures
Defines the alias target `unw_get_accessors_int()` and exports `unw_get_accessors(unw_addr_space_t as)`.

## Control Flow
The public function ensures target initialization has happened, then returns `&as->acc`.

## Dependencies
Depends on `unwind_i.h` and `tdep_init_done` / `tdep_init()`.

## Integration Points
Used by generic code that needs to fetch the accessors associated with an HPPA address space, including the DWARF backend and any external callers of the public API.

## Risks
Very low local complexity. The main assumption is that every address space has a valid `acc` table once initialization is complete.

## Test/Build Signals
Indirectly validated by any path that obtains accessors and then performs memory/register operations through them.
