# Research: sources/gcc/libssp/ssp/stdio.h

## Purpose
Defines fortify-aware stdio shims that replace selected libc declarations with inline wrappers or builtin redirects whenever `__SSP_FORTIFY_LEVEL > 0`.

## Important APIs/data structures
- Undefines and rebinds `sprintf`, `vsprintf`, `snprintf`, `vsnprintf`, `gets`, and `fgets`.
- Declares checked backends `__sprintf_chk`, `__vsprintf_chk`, `__snprintf_chk`, `__vsnprintf_chk`, and `__gets_chk`.
- Uses `__SSP_REDIRECT`, `__ssp_bos`, and compiler builtins such as `__builtin___sprintf_chk`.

## Control flow
At preprocessing time the header swaps the public function names to builtins or inline wrappers. Formatted-output macros directly call the corresponding GCC builtins with the destination object size. `gets` and `fgets` use inline functions: `gets` dispatches to `__gets_chk` when the object bound is known and otherwise to the alias of libc `gets`; `fgets` checks `__n` against the known destination size and aborts via `__chk_fail()` before calling the alias.

## Dependencies
Depends on base `ssp.h` support macros, the next system `<stdio.h>`, `<stdarg.h>`, GCC object-size builtins, and runtime symbols implemented in `gets-chk.c`, `snprintf-chk.c`, `sprintf-chk.c`, `vsnprintf-chk.c`, `vsprintf-chk.c`, and `ssp.c`.

## Integration points
This header is the compiler-facing front door for the stdio portion of libssp. User code including fortified headers sees these rewrites, while the runtime library provides the corresponding `__*_chk` symbols.

## Risks
Because much of the logic is macro-based, behavior depends heavily on compiler builtin support and accurate object-size inference. The `gets` compatibility fallback intentionally retains an unsafe path when the compiler cannot determine a bound, and the header must coexist cleanly with system headers that may already provide similar fortify definitions.

## Test/build signals
Build success requires the `ssp.h` generator and `include_next` plumbing to work. Good runtime signals include macro expansion to checked builtins, `fgets` rejecting oversized `n` values, and `gets` using `__gets_chk` when the destination size is known at compile time.
