# Research: sources/libtool/libltdl/libltdl/lt__glibc.h

## Purpose
This header bridges glibc-dependent helper APIs for libltdl, providing fallback symbol remapping for `argz` and importing singly linked list helpers into libltdl’s internal namespace.

## Important APIs/data structures
- Preprocessor remapping from generic `argz_*` names to `lt__argz_*` names when the platform lacks usable system argz support.
- Conditional inclusion of either `<argz.h>` or `<lt__argz.h>`.
- Macro remapping for all `slist_*` functions to `lt__slist_*`.
- Includes `<slist.h>` after the renaming.

## Control flow
At compile time the header checks `HAVE_ARGZ_H` and `HAVE_WORKING_ARGZ`. If system argz is missing or broken, it undefines any existing `argz_*` macros and remaps those APIs into the libltdl-private namespace before including the fallback declarations. Otherwise it exposes the native `<argz.h>` declarations. Independently, it remaps the singly linked list API into `lt__`-prefixed names and then includes `slist.h`.

## Dependencies
- `config.h` or `LT_CONFIG_H`.
- Fallback header `lt__argz.h` and list header `slist.h`.
- System `<argz.h>` when available.

## Integration points
- Included by `lt__argz_.h` under `LTDL` and by `lt__private.h`.
- Serves as the compatibility layer that lets the rest of libltdl use `argz_*` and `slist_*` without caring whether the implementation is native or bundled.

## Risks
- Heavy macro renaming can make debugging and symbol tracing harder.
- Include-order sensitivity matters because the file intentionally undefines and redefines common identifiers.
- Assumes bundled `slist` and fallback argz implementations stay API-compatible with their intended callers.

## Test/build signals
- Configure feature macros choose the fallback or native branch.
- Successful compilation across libc variants is the main build signal this portability layer exists to support.
