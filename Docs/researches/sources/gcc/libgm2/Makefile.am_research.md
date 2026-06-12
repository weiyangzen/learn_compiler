# Research: sources/gcc/libgm2/Makefile.am

## Purpose
Defines the Automake source for building the top-level `libgm2` runtime/library subtree, including recursive subdirectories, multilib propagation, and tool/flag forwarding from the GCC toplevel build.

## Important APIs/data structures
- Automake metadata: `AUTOMAKE_OPTIONS = 1.8 foreign`, `ACLOCAL_AMFLAGS = -I .. -I ../config`, `SUFFIXES`.
- Path/tool variables: `gcc_version`, `TOP_GCCDIR`, `GCC_DIR`, `GM2_SRC`, `toolexeclibdir`, `GM2_FOR_TARGET`.
- Recursive layout: `SUBDIRS = libm2min libm2log libm2cor libm2iso libm2pim`.
- Flag forwarding block: `AM_MAKEFLAGS` and `FLAGS_TO_PASS`.
- Includes `$(top_srcdir)/../multilib.am` for multilib support.

## Control flow
- This is declarative build logic rather than executable code.
- The makefile computes GCC source/build-relative directories, sets Darwin rpath behavior, builds a large quoted `AM_MAKEFLAGS` list, and relies on recursive make in the listed subdirectories.
- Multilib support is pulled in at the end so standard `multi-do` / `multi-clean` rules become available.

## Dependencies
- Depends on Automake/Autoconf expansion, GCC top-level build variables, `multilib.am`, and helper substitutions like `@get_gcc_base_ver@`.
- The forwarded variables assume integration with GCC’s recursive build system rather than standalone use.

## Integration points
- Feeds `automake` to produce `Makefile.in`.
- Coordinates the five `libm2*` component subdirectories and propagates compiler/linker/install variables into them.
- Ties libgm2 into GCC’s multilib and toolchain install layout.

## Risks
- The large flag-forwarding list is a maintenance hotspot; missing one propagated variable can break cross or multilib builds subtly.
- The Darwin branch sets `DARWIN_AT_RPATH=yes` in both branches, which may be intentional but is easy to misread as dead conditional logic.
- Comments explicitly note that editing this file requires autoreconf regeneration.

## Test/build signals
- Build-system changes here should be validated with autoreconf/automake regeneration and recursive `make` in multilib and cross configurations.
- Since this file has no runtime behavior, success signals are generated `Makefile.in` diffs and successful subdir builds/install rules.
- The comment naming `autoreconf2.64` is a historical process signal for maintainers.
