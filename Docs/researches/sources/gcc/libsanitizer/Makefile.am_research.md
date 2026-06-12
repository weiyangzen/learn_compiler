# Research: sources/gcc/libsanitizer/Makefile.am

## Purpose
Top-level Automake input for the `libsanitizer` subtree, defining recursive subdirectories, installed sanitizer headers, and multilib-aware recursive make behavior.

## Important APIs/data structures
- Variables:
  - `ACLOCAL_AMFLAGS`
  - `sanincludedir`
  - `nodist_saninclude_HEADERS`
  - `SUBDIRS`
  - `DIST_SUBDIRS`
  - `AM_MAKEFLAGS`
  - `nodist_toolexeclib_HEADERS`
  - `gcc_version`
- Included fragment: `$(top_srcdir)/../multilib.am`

## Control flow
- Conditionally populates `SUBDIRS` based on feature tests:
  - `SANITIZER_SUPPORTED`
  - `USING_MAC_INTERPOSE`
  - `LIBBACKTRACE_SUPPORTED`
  - `TSAN_SUPPORTED`
  - `HWASAN_SUPPORTED`
- Exposes sanitizer public headers for installation under GCC’s target-specific include directory.
- Defines a large `AM_MAKEFLAGS` pass-through block to preserve top-level GCC make-variable settings during recursive builds.
- Includes `multilib.am`, which supplies the recursive multilib targets used by the generated makefile.

## Dependencies
- Autoconf/Automake conditionals configured at the GCC top level.
- `../multilib.am`
- GCC helper script `get_gcc_base_ver`

## Integration points
- Generates [`sources/gcc/libsanitizer/Makefile.in`](../../../../../sources/gcc/libsanitizer/Makefile.in).
- Drives recursive entry into sanitizer runtime subdirectories such as `asan`, `lsan`, `ubsan`, `tsan`, and `hwasan`.
- Installs generated `libsanitizer.spec` into the toolexeclib area.

## Risks
- Recursive build behavior depends on many configure-time conditionals; a stale `Makefile.in` can mask changes until regeneration.
- The duplicated pass-through variables in `AM_MAKEFLAGS` are easy to let drift from GCC top-level expectations.
- `DIST_SUBDIRS = $(SUBDIRS)` is enough for distclean only if conditionals are resolved correctly.

## Test/build signals
- Healthy builds recurse into the expected sanitizer subdirectories for the configured target.
- Header installation layout under `$(libdir)/gcc/.../include/sanitizer` is a strong integration signal.
- Regeneration with automake should reproduce the matching `Makefile.in` structure.
