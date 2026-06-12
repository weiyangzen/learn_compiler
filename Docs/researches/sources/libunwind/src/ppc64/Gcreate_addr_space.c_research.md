# Research: sources/libunwind/src/ppc64/Gcreate_addr_space.c

## Purpose
Allocates a PPC64 remote address-space object and chooses its byte order and ABI defaults. This is where remote unwinding gets a PPC64-specific `unw_addr_space`.

## Important APIs/Data Structures
Main API is `unw_create_addr_space(unw_accessors_t *a, int byte_order)`. Important fields are `as->acc`, `as->big_endian`, and `as->abi`.

## Control Flow
In non-local-only builds it validates the byte order, allocates and zeroes the address-space object, copies the accessor table, chooses endianness, then assigns ELFv1 or ELFv2 using FreeBSD/version/endian heuristics. In `UNW_LOCAL_ONLY` it returns `NULL`.

## Dependencies
Depends on `<stdlib.h>`, `libunwind_i.h`, PPC64 byte-order helpers, and ABI constants.

## Integration Points
Used by remote PPC64 unwinding, function-address normalization, and ABI-sensitive step logic that needs `as->abi` later.

## Risks
Main risk is ABI misclassification. The source explicitly uses heuristics because there is no direct ABI input, so mixed or unusual environments can be wrong.

## Test/Build Signals
Build signal is the compile-time gating and ABI macro availability. Runtime signal is correct behavior on ELFv1 vs ELFv2 PPC64 targets.
