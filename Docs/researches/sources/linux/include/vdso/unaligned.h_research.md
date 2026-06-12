# Research: sources/linux/include/vdso/unaligned.h

## Purpose
This header provides vDSO-safe unaligned load/store macros that avoid undefined behavior and strict-aliasing issues.

## Important APIs/Data Structures
`__get_unaligned_t(type, ptr)` copies bytes from an arbitrary address into a scalar of `type`. `__put_unaligned_t(type, val, ptr)` copies a scalar value into an arbitrary address. Both use `__builtin_memcpy`.

## Control Flow
Callers expand the macros at access sites; the compiler emits suitable byte or unaligned-safe memory operations while preserving type size.

## Dependencies
It includes `<linux/compiler_types.h>` for `__always_unused` and scalar type helpers.

## Integration Points
It integrates with vDSO code that must parse or write packed data without relying on architecture unaligned access support.

## Risks
The macros intentionally cast to `void *` to avoid UBSAN warnings; callers still must ensure the pointed memory is valid for the copied size.

## Test/Build Signals
Signals include UBSAN-clean builds, successful vDSO compilation, and correct behavior on architectures that trap unaligned accesses.
