# Research: sources/gcc/libiberty/acinclude.m4

## Purpose
This file defines local autoconf macros used by `libiberty` configuration. Its job is to detect broken or missing libc behavior and synthesize the preprocessor definitions and replacement-object selections that the C compatibility files in this subset depend on.

## Important APIs/data structures
- `libiberty_AC_FUNC_STRNCMP` checks for a working `strncmp` and schedules `AC_LIBOBJ([strncmp])` if the system implementation reads past string ends.
- `libiberty_AC_DECLARE_ERRNO` probes whether `errno` needs an explicit declaration and defines `NEED_DECLARATION_ERRNO`.
- `libiberty_NEED_DECLARATION(name)` generalizes that pattern for arbitrary functions, defining `NEED_DECLARATION_*`.
- `libiberty_AC_FUNC_C_ALLOCA` computes `CRAY_STACKSEG_END` and `STACK_DIRECTION`, which are consumed by `alloca.c`.

## Control flow
Each macro wraps a cached configure-time test. `libiberty_AC_FUNC_STRNCMP` uses `AC_TRY_RUN` with an `mmap`-based probe to detect SunOS-style overreads, then requests the replacement object if the test fails. `libiberty_AC_DECLARE_ERRNO` and `libiberty_NEED_DECLARATION` use compile tests to decide whether missing declarations should be compensated with preprocessor defines. `libiberty_AC_FUNC_C_ALLOCA` first checks for Cray hooks, then runs a small program to infer stack growth direction and emits `STACK_DIRECTION` into `config.h`.

## Dependencies
- Depends on autoconf primitives such as `AC_DEFUN`, `AC_CACHE_CHECK`, `AC_TRY_RUN`, `AC_TRY_COMPILE`, `AC_DEFINE`, and `AC_LIBOBJ`.
- Pulls in `AC_FUNC_MMAP` for the `strncmp` probe.
- Encodes direct knowledge of runtime facilities like `/dev/zero`, `mmap`, and Cray stack hooks.

## Integration points
- `aclocal.m4` includes this file, making these macros available to `configure.ac`.
- The outputs feed directly into `config.h` and `LIBOBJS`, affecting whether this subset's files like `alloca.c` and `strncmp.c` are built.
- `Makefile.in` consumes the resulting substitutions through `@LIBOBJS@` and `config.h` dependencies.

## Risks
- Several probes use `AC_TRY_RUN`, so cross-compiles may fall back to defaults rather than measured results.
- The `strncmp` test is platform-specific and assumes memory-mapping behavior that may be awkward on constrained environments.
- The macros use older autoconf idioms, which are stable for GCC’s build but harder to modernize safely.
- Incorrect stack-direction detection would directly break `alloca.c` reclamation logic.

## Test/build signals
- This file is named in `Makefile.in`’s `aclocal_deps`, so changes force `aclocal.m4` and then `configure` regeneration in maintainer workflows.
- The presence of `AC_LIBOBJ` selections is a strong signal that many compatibility C files are only conditionally linked after configure probes pass or fail.
- `STACK_DIRECTION` and `CRAY_STACKSEG_END` are explicit build-time signals feeding `alloca.c`.
