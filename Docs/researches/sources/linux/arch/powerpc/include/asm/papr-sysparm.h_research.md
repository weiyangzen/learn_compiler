# Research: sources/linux/arch/powerpc/include/asm/papr-sysparm.h

## Purpose
Defines the kernel-side wrapper types and function prototypes for the PAPR RTAS system-parameter interface.

## Important APIs/data structures
- `papr_sysparm_t` wraps the numeric token and `mk_papr_sysparm()` constructs constants.
- Predefined tokens such as `PAPR_SYSPARM_SHARED_PROC_LPAR_ATTRS`, `PAPR_SYSPARM_PROC_MODULE_INFO`, and `PAPR_SYSPARM_LPAR_NAME` name commonly used parameters.
- `struct papr_sysparm_buf` describes the RTAS buffer layout with a big-endian length and opaque value payload.
- `papr_sysparm_buf_alloc()`, `papr_sysparm_buf_free()`, `papr_sysparm_set()`, and `papr_sysparm_get()` provide the operational interface.

## Control flow
Callers allocate a work buffer, populate or receive a `papr_sysparm_buf`, and pass a typed token to get/set operations that marshal the request into RTAS firmware calls.

## Dependencies
Includes the UAPI `asm/papr-sysparm.h` for shared constants such as `PAPR_SYSPARM_MAX_OUTPUT`.

## Integration points
Used by pSeries/PAPR management code that queries or sets firmware-exposed LPAR and platform attributes.

## Risks
Because this is a firmware-facing buffer contract, the big-endian length field and max-output sizing must remain exact.

## Test/build signals
Signals include pSeries builds and runtime parameter query/set paths for defined PAPR tokens.
