# Research: sources/gcc/libphobos/Makefile.am

## Purpose
This Automake source file defines the top-level recursive build behavior for `libphobos`, GCC’s D standard library tree. It decides whether the library is enabled, propagates tool and flag variables into subdirectory builds, and integrates multilib support.

## Important APIs/Data Structures
- Conditional recursion:
  - `if ENABLE_LIBPHOBOS`
  - `SUBDIRS = libdruntime src testsuite`
  - otherwise `SUBDIRS =`
- Autotools configuration:
  - `ACLOCAL_AMFLAGS = -I . -I .. -I ../config`
- Multilib / recursive build plumbing:
  - `MAKEOVERRIDES=`
  - `AM_MAKEFLAGS = ...`
  - `FLAGS_TO_PASS = $(AM_MAKEFLAGS)`
  - `include $(top_srcdir)/../multilib.am`
- The large `AM_MAKEFLAGS` list explicitly forwards build tools, target/build compilers, install tools, directory variables, and warning controls into recursive makes.

## Control Flow
- Build recursion is gated entirely by `ENABLE_LIBPHOBOS`.
- When enabled, top-level `make` recurses into `libdruntime`, `src`, and `testsuite`; when disabled, no subdirectories are built.
- `AM_MAKEFLAGS` exists to work around GNU make behavior around `MAKEFLAGS` expansion from the GCC toplevel build, ensuring recursive submakes receive the expected values.
- Inclusion of `multilib.am` delegates multilib-specific target expansion and cleaning behavior to the shared GCC build infrastructure.

## Dependencies
- Depends on Automake condition `ENABLE_LIBPHOBOS`, which must be defined during configure generation.
- Includes `../multilib.am` from the GCC tree.
- Assumes recursive subdirectories `libdruntime`, `src`, and `testsuite` exist and provide their own make logic.

## Integration Points
- Integrates directly with GCC toplevel recursive builds by forwarding many variables like `GDC_FOR_TARGET`, `PICFLAG_FOR_TARGET`, `RUNTESTFLAGS`, and install paths.
- Connects libphobos to GCC multilib handling through the included `multilib.am`.
- Test execution is represented structurally through the inclusion of the `testsuite` subdirectory.

## Risks
- The correctness of recursive builds depends on forwarding exactly the right variable set; omissions can create host/target mix-ups in cross builds.
- `MAKEOVERRIDES=` deliberately suppresses some default make propagation behavior, so changes here can affect reproducibility in non-obvious ways.
- `SUBDIRS` is empty when disabled, which is simple but means any accidental direct assumptions about subdir presence in generated rules would fail downstream.

## Test/Build Signals
- This file is itself a build signal: the presence of `testsuite` in `SUBDIRS` shows tests are part of the normal enabled recursive build.
- Cross and multilib builds are primary validation targets because the file mostly exists to propagate variables correctly in those environments.
