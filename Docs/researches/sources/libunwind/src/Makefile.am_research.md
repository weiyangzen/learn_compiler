# Research: sources/libunwind/src/Makefile.am

## Purpose
This Automake file is the canonical source-manifest and library-layout description for libunwind `src/`. It enumerates common, local-only, generic, OS-specific, and per-architecture sources, plus optional side libraries such as ptrace, coredump, and setjmp.

## Important APIs/Data Structures
- Automake variables such as `libunwind_la_SOURCES_*`, `libunwind_*_la_SOURCES`, `lib_LTLIBRARIES`, and `noinst_LTLIBRARIES` are the core data structures.
- Conditionals like `BUILD_PTRACE`, `BUILD_COREDUMP`, `!REMOTE_ONLY`, and OS selectors choose which libraries and source lists are active.
- Architecture-specific sections wire files like `aarch64/getcontext.S`, `arm/Gos-linux.c`, and `arm/siglongjmp.S` into the proper libtool targets.

## Control Flow
The file begins with shared versioning and library declarations, builds up reusable source-list fragments for common code, local-only code, generic code, OS-specific code, and each architecture, then selects the final library targets based on the configured architecture and platform. Late sections also add install symlinks and set the `EXTRA_DIST` list so distribution tarballs contain the same source set.

## Dependencies
- Depends on Automake/libtool conventions and the configure-time variables that decide architecture, OS, and optional library support.
- Must be kept in sync with `src/CMakeLists.txt` for projects that support both build systems.

## Integration Points
- This file is the strongest build-time integration point for the listed ARM and AArch64 sources because it shows exactly which library each one lands in.
- It also explains how `scripts/make-L-files` output, `gen-offsets` products, and setjmp assembly stubs connect to the build.

## Risks
- The file is large and highly repetitive, which makes omissions and cross-architecture drift easy to introduce.
- Because OS-specific ARM files are selected late in the file, subtle platform changes can accidentally reshuffle which signal-frame implementation is built.
- The listed source is 879 lines long, so review effort should be scaled to a relatively large implementation surface.

## Test/Build Signals
Automake generation, libtool link steps, and architecture-specific build success are the primary signals. There are no runtime tests in the file itself.
