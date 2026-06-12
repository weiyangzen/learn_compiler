# Research: sources/gcc/libquadmath/acinclude.m4

## Purpose
This local Autoconf macro file extends libquadmath's configure logic with bundled macro includes and one custom feature probe. Its main semantic contribution is checking whether `<math.h>` exposes the POSIX `signgam` variable.

## Important APIs/data structures
- `sinclude(../libtool.m4)`, `sinclude(../config/enable.m4)`, and `sinclude(../config/cet.m4)` pull in shared macro definitions without failing if absent at aclocal processing time.
- The `ifelse` block defines no-op/autosatisfied placeholders for `LIBTOOL`, `AM_PROG_LIBTOOL`, `AC_LIBTOOL_DLOPEN`, and `AC_PROG_LD` so aclocal prefers local macro sources over installed copies.
- `AC_DEFUN([LIBQUAD_CHECK_MATH_H_SIGNGAM], [...])` is the local configure probe.
- The probe caches into `libgfor_cv_have_math_h_signgam`, temporarily appends `-Werror` to `CFLAGS`, and uses `AC_COMPILE_IFELSE` on a program that writes to `signgam`.
- On success it emits `AC_DEFINE(HAVE_MATH_H_SIGNGAM, 1, ...)`.

## Control flow
- During aclocal/autoconf processing, the `sinclude` directives and compatibility macro definitions are folded into the generated `aclocal.m4` / `configure` outputs.
- When `LIBQUAD_CHECK_MATH_H_SIGNGAM` is invoked from configure logic, it:
  - Saves `CFLAGS`.
  - Adds `-Werror` so availability warnings become probe failures.
  - Compiles a tiny `<math.h>` test that assigns to `signgam`.
  - Restores `CFLAGS`.
  - Defines `HAVE_MATH_H_SIGNGAM` if the compile succeeded.

## Dependencies
- Autoconf macro engine and the shared macro files in the parent/config directories.
- A working C compiler and `<math.h>` during configure tests.
- The cache variable naming (`libgfor_cv_*`) shows this probe was inherited from libgfortran logic.

## Integration points
- Feeds into libquadmath's generated configure machinery through `aclocal.m4` and eventually `config.h`.
- The `HAVE_MATH_H_SIGNGAM` define can gate source code that needs POSIX `signgam` support.
- Shares build-system conventions with sibling GCC runtime libraries by reusing common config macros.

## Risks
- The macro file intentionally reuses libgfortran-derived naming and comments, which is practical but can obscure ownership during maintenance.
- Using `-Werror` makes the probe stricter and more reproducible, but also more sensitive to compiler warning-policy changes.
- Local placeholder definitions for libtool-related macros are subtle; if their expectations diverge from newer tooling, aclocal regeneration can become confusing.

## Test/build signals
- Successful configure runs should cache and report the `math.h`/`signgam` probe result.
- `config.h` defining `HAVE_MATH_H_SIGNGAM` is the downstream observable signal from the custom macro.
- Regeneration of `aclocal.m4` and `configure` is the build-system signal that this file is being consumed.
