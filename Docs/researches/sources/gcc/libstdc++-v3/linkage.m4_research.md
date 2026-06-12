# Research: sources/gcc/libstdc++-v3/linkage.m4

## Purpose
Defines autoconf macros used by libstdc++ configuration to verify that selected C library and math library functions are visible to the C++ compiler and have linkable C linkage.

## Important APIs/Data Structures
- Math declaration/linkage macros: `GLIBCXX_CHECK_MATH_DECL_1/2/3`, `GLIBCXX_CHECK_MATH_DECL_AND_LINKAGE_1/2/3`, and `GLIBCXX_CHECK_MATH_DECLS_AND_LINKAGES_1`.
- Stdlib declaration/linkage macros: `GLIBCXX_CHECK_STDLIB_DECL_AND_LINKAGE_0/1/2/3`.
- Aggregate probes: `GLIBCXX_CHECK_STDLIB_SUPPORT` and `GLIBCXX_CHECK_MATH_SUPPORT`.
- Cached results are stored in autoconf cache variables such as `glibcxx_cv_func_<name>_use`.

## Control Flow
Each low-level macro switches to C++ language mode, attempts a small compile using `<math.h>` or `<stdlib.h>`, caches the result, and conditionally runs `AC_CHECK_FUNCS`. The batch math macro builds a derived function list with `patsubst` and performs an all-or-nothing declaration probe to save configure time. The two aggregate macros temporarily set `CXXFLAGS` to `-fno-builtin -D_GNU_SOURCE`, and `GLIBCXX_CHECK_MATH_SUPPORT` also checks `libm` before probing many float and long-double entry points.

## Dependencies
Depends on autoconf M4 primitives such as `AC_DEFUN`, `AC_TRY_COMPILE`, `AC_CHECK_FUNCS`, `AC_CHECK_LIB`, and language save/restore helpers. The compile probes include standard C headers and assume a working configure-time compiler.

## Integration Points
`Makefile.in` files in this subtree list `linkage.m4` among `am__aclocal_m4_deps`, showing it feeds `configure.ac` regeneration. The macros ultimately define `HAVE_*` feature tests that gate libstdc++ source and header behavior on the target C library.

## Risks
The probes are tied to configure-time compiler behavior and can be fooled by nonstandard headers, unusual builtins, or target wrappers. The batch-check optimization trades granularity for speed: one missing declaration suppresses all macros in that batch. The file still uses older autoconf probe style (`AC_TRY_COMPILE`), which is maintenance-sensitive during toolchain upgrades.

## Test/Build Signals
This file is purely build-system logic. Signals include cache variables, generated `HAVE_*` defines, successful `-lm` detection, and the explicit aclocal dependency on `linkage.m4` in generated `Makefile.in` files.
