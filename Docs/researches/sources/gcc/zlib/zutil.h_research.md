# Research: sources/gcc/zlib/zutil.h

## Purpose
`zutil.h` is the internal support header for zlib implementation files. It is not part of the public application-facing API; instead it centralizes internal type aliases, portability macros, error helpers, allocator wrappers, OS-code detection, fallback memory declarations, and debug tracing hooks.

## Important APIs/Data Structures
The header defines internal aliases such as `uch`, `ush`, `ulg`, and optional `Z_U8`.
`z_errmsg` is declared as the canonical static error-string table.
`ERR_MSG(err)` and `ERR_RETURN(strm, err)` encapsulate zlib error-message selection and assignment into a stream.
`ZALLOC`, `ZFREE`, and `TRY_FREE` wrap allocator hooks stored in `z_stream`.
`Trace*` and `Assert` macros expose debug tracing when `ZLIB_DEBUG` is enabled.
`zmemcpy`, `zmemcmp`, and `zmemzero` are either mapped to libc/far-memory helpers or declared as internal functions to be supplied by `zutil.c`.

## Control Flow
The file contributes almost no runtime control flow; its effect is almost entirely through preprocessor selection. Platform macros determine `OS_CODE`, file-opening behavior, whether hidden symbol visibility is used, whether custom memory operations are needed, and which debug diagnostics compile in.

## Dependencies
It includes `zlib.h` as the underlying public contract and conditionally includes standard headers such as `<stddef.h>`, `<string.h>`, `<stdlib.h>`, `<limits.h>`, and `<stdio.h>`. Several branches depend on legacy target macros for DOS, VMS, OS/2, classic MacOS, Windows, and other historical environments.

## Integration Points
`zutil.c` implements the declarations and macros defined here.
Other zlib internals depend on `ERR_RETURN`, `ZALLOC`/`ZFREE`, and the debug macros to standardize error propagation and allocation strategy.
The `OS_CODE` definitions feed gzip header generation in implementation files that need to stamp the originating operating system.

## Risks
This header is a dense portability layer. Small macro changes can alter allocator semantics, visibility, or target feature selection across the library.
The fallback-memory and legacy-platform branches are difficult to exercise on modern hosts, which increases the chance of latent bit-rot.
Because it exposes internal-only contracts, accidental inclusion by application code would create unsupported source dependencies.

## Test/Build Signals
The file advertises build signals through macros instead of tests: `HAVE_HIDDEN`, `ZLIB_DEBUG`, `HAVE_MEMCPY`, `SYS16BIT`, `Z_SOLO`, and large-file toggles all materially change compiled behavior.
The comment warning against application use is itself a maintenance signal: compatibility expectations here are intentionally weaker than in `zlib.h`.
