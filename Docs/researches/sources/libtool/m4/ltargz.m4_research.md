# Research: sources/libtool/m4/ltargz.m4

## Purpose
`LT_FUNC_ARGZ` is a portability probe for libtool/libltdl builds that need GNU `argz` helpers. It decides whether the host C library implementation is usable or whether libtool must ship and compile its fallback `lt__argz` support.

## Important APIs/Data Structures
- Defines the autoconf macro `LT_FUNC_ARGZ`.
- Produces `LT_ARGZ_H`, substituted into generated makefiles.
- Uses `AC_LIBOBJ([lt__argz])` to pull in the fallback object when system support is missing or known-bad.

## Control Flow
- Requires `AC_PROG_SED`, checks for `argz.h`, `error_t`, and the standard `argz_*` function family.
- If functions are missing, it immediately selects `lt__argz.h` plus `lt__argz`.
- If functions exist, it runs a cached host check for “argz actually works”, with a special-case branch for older Cygwin releases based on `uname -r`.
- On success it defines `HAVE_WORKING_ARGZ`; otherwise it falls back to the bundled implementation.

## Dependencies
- Autoconf primitives: `AC_REQUIRE`, `AC_CHECK_HEADERS`, `AC_CHECK_TYPES`, `AC_CHECK_FUNCS`, `AC_CACHE_CHECK`, `AC_SUBST`.
- Host OS detection via `host_os` and `uname`.
- The libtool replacement source/object `lt__argz`.

## Integration Points
- Consumed from `ltdl.m4` through `AC_REQUIRE([LT_FUNC_ARGZ])` inside `_LTDL_SETUP`.
- Affects whether libltdl builds against libc `argz` or ships its private compatibility layer.

## Risks
- The runtime-quality check is heuristic and explicitly special-cases Cygwin rather than executing a portable runtime test.
- Cross-compiles degrade to a cached guess on affected platforms.
- Incorrect `host_os` classification would silently select the wrong implementation path.

## Test/Build Signals
- Success surfaces as `LT_ARGZ_H` and optionally `HAVE_WORKING_ARGZ` in generated configuration output.
- Failure or partial support causes `AC_LIBOBJ([lt__argz])`, which is the main build signal that fallback code is being compiled.
