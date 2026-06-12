# Research: sources/libtool/libltdl/libltdl/lt__strl.h

## Purpose
This header provides portable declarations and macro fallbacks for `strlcpy` and `strlcat`, letting libltdl use bounded string-copy operations even on systems that do not ship those APIs.

## Important APIs/data structures
- Conditional macro remapping:
  - `strlcat(dst, src, dstsize)` -> `lt_strlcat(...)`
  - `strlcpy(dst, src, dstsize)` -> `lt_strlcpy(...)`
- Function declarations `lt_strlcat` and `lt_strlcpy`.

## Control flow
This is a preprocessor-only portability layer. If the configure results indicate `HAVE_STRLCAT` or `HAVE_STRLCPY` are absent, the header rewrites those identifiers to libltdl-provided implementations and declares them with `LT_SCOPE`. Otherwise it leaves the system APIs in place.

## Dependencies
- `config.h` or `LT_CONFIG_H`.
- `<string.h>` and `lt_system.h`.

## Integration points
- Included by `lt__private.h`.
- `dyld.c` in this subset uses `strlcpy`, relying on this header to supply a fallback when the platform lacks it.

## Risks
- Macro replacement can obscure whether a call site binds to a system or bundled implementation.
- Correct truncation semantics depend on the unseen implementation matching the BSD `strl*` contract.

## Test/build signals
- Configure-time feature checks determine whether bundled implementations are needed.
- Successful compilation of call sites using `strlcpy`/`strlcat` across platforms is the intended portability signal.
