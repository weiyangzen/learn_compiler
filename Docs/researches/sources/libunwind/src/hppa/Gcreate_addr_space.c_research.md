# Research: sources/libunwind/src/hppa/Gcreate_addr_space.c

## Purpose
Creates an HPPA address-space object for remote unwinding with a caller-supplied accessor table.

## Important APIs/Data Structures
Exports `unw_create_addr_space(unw_accessors_t *a, int byte_order)`, returning `unw_addr_space_t`.

## Control Flow
On local-only builds it returns `NULL`. Otherwise it rejects byte orders other than HPPA’s big-endian expectation, allocates and zeroes an address-space object, copies the accessor table into `as->acc`, and returns the new object.

## Dependencies
Depends on `unwind_i.h` and libc allocation.

## Integration Points
Used by remote unwinding clients that need an HPPA-specific address space but will provide their own memory/register access callbacks.

## Risks
The constructor does very little initialization beyond copying accessors. Callers are responsible for any additional cache or policy setup expected by generic DWARF code.

## Test/Build Signals
Runtime checks should verify byte-order rejection, successful remote cursor initialization using the returned address space, and proper interaction with generic cache defaults.
