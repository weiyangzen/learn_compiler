# Research: sources/gcc/libsanitizer/acinclude.m4

## Purpose
Minimal local aclocal input that pulls in libtool and GCC-shared configure macros and preserves Automake’s expectation that `LIBTOOL` is substituted.

## Important APIs/data structures
- `sinclude(../libtool.m4)`
- `sinclude(../config/enable.m4)`
- `sinclude(../config/cet.m4)`
- Fallback macro block:
  - `AC_SUBST(LIBTOOL)`
  - `AC_DEFUN([AM_PROG_LIBTOOL])`

## Control flow
- No runtime control flow; this is m4 preprocessing input.
- `sinclude` tolerates missing macro files.
- The `ifelse` wrapper intentionally avoids importing an installed `libtool.m4` while still ensuring Automake sees a definition path for `LIBTOOL`.

## Dependencies
- GCC top-level macro files in `../` and `../config`.
- Autoconf/Automake/libtool macro processors.

## Integration points
- Included from [`sources/gcc/libsanitizer/aclocal.m4`](../../../../../sources/gcc/libsanitizer/aclocal.m4).
- Contributes to generation of `configure` and `Makefile.in` for `libsanitizer`.

## Risks
- Small file, but high leverage: a missing include path here can break the entire autoreconf chain.
- The fake `AM_PROG_LIBTOOL` definition is intentionally subtle; maintainers unfamiliar with the pattern may remove it incorrectly.

## Test/build signals
- Successful `aclocal` / `autoconf` regeneration is the only meaningful validation.
- Breakage usually appears as missing macro errors or absent `LIBTOOL` substitutions in generated files.
