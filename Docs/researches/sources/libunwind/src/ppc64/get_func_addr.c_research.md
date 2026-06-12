# Research: sources/libunwind/src/ppc64/get_func_addr.c

## Purpose
Canonicalizes PPC64 function addresses across ELFv1 and ELFv2 ABIs. On ELFv1 it dereferences the function descriptor; on ELFv2 it returns the address unchanged.

## Important APIs/Data Structures
Only API is `tdep_get_func_addr(unw_addr_space_t as, unw_word_t addr, unw_word_t *entry_point)`. Important data is `as->abi` and the accessor table returned by `unw_get_accessors_int(as)`.

## Control Flow
If `as->abi == UNW_PPC64_ABI_ELFv1`, it reads the first word of the function descriptor through `access_mem` into `*entry_point`. Otherwise it stores `addr` directly.

## Dependencies
Depends on `unwind_i.h`, ABI constants, and the configured address-space accessors.

## Integration Points
Used by symbol/procedure lookup paths that need a true instruction entry point rather than a descriptor address.

## Risks
Main risk is wrong ABI classification, which would either skip a required dereference or treat a code address as a descriptor.

## Test/Build Signals
Runtime signal is especially important on ELFv1 systems where descriptor dereference is mandatory.
