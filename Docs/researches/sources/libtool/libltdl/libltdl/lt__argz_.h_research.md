# Research: sources/libtool/libltdl/libltdl/lt__argz_.h

## Purpose
This header exposes libltdl’s internal `argz` compatibility API for systems that do not provide glibc-style `argz` support.

## Important APIs/data structures
- Declares `error_t`-returning functions: `argz_append`, `argz_create_sep`, `argz_insert`.
- Declares iterators/mutators: `argz_next` and `argz_stringify`.
- Uses `char **pargz` plus `size_t *pargz_len` as the core argz buffer representation.
- Under `LTDL`, the declarations are namespaced and exported with `LT_SCOPE`; otherwise the header becomes a plain declaration set.

## Control flow
The file mainly selects declaration mode. It includes `lt__glibc.h` and `lt_system.h` when building as part of libltdl, or defines `LT_SCOPE` away for external/non-LTDL compilation contexts. The actual argz behavior is implemented elsewhere; this header defines the interface for creating, appending, inserting, iterating, and flattening NUL-separated string vectors.

## Dependencies
- Standard headers `stdlib.h`, `errno.h`, and `sys/types.h`.
- Optional `lt__glibc.h`/`lt_system.h` when `LTDL` is defined.

## Integration points
- Included by `lt__glibc.h` when the platform lacks usable system `argz`.
- Supports libltdl features that need glibc-like string-vector handling without taking a hard dependency on glibc itself.

## Risks
- API compatibility relies on `error_t` and argz semantics matching callers’ expectations.
- Namespace remapping is indirect; incorrect include ordering could create confusion between system and libltdl argz symbols.
- No implementation is visible here, so callers must trust external length and memory invariants.

## Test/build signals
- Presence or absence of `HAVE_ARGZ_H` and `HAVE_WORKING_ARGZ` during configure determines whether these declarations are exercised.
- Successful build linkage is the main signal that fallback argz support is available.
