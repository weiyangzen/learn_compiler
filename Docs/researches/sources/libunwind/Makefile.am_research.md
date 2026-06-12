# Research: sources/libunwind/Makefile.am

## Purpose
This is the top-level automake manifest for `libunwind`. It decides which public headers are installed, which internal headers are distributed, and which subdirectories participate in the autotools build based on configure-time conditionals.

## Important APIs/Data Structures
- `include_HEADERS` and `nodist_include_HEADERS` control installed public/generated headers.
- `noinst_HEADERS` enumerates private infrastructure headers across all supported architectures.
- `SUBDIRS` is conditionally extended with `tests` and `doc`.
- `EXTRA_DIST` and `MAINTAINERCLEANFILES` manage bootstrap/distribution artifacts.

## Control Flow
- Header installation is gated by automake conditionals such as `BUILD_PTRACE`, `BUILD_COREDUMP`, `ARCH_*`, `REMOTE_ONLY`, and `BUILD_UNWIND_HEADER`.
- The build always descends into `src`, and optionally into `tests` and `doc`.
- Private headers are always distributed for source builds even when not installed as public API.

## Dependencies
- Consumes conditionals and substitutions created in `configure.ac`.
- Reflects the architecture header set under `include/` and generated headers from `configure`.

## Integration Points
- This file is the bridge from configure-time feature detection to actual install/build layout.
- It determines which of the architecture-specific headers in this work item become public on a given target.

## Risks
- Conditional drift between `configure.ac` and `Makefile.am` can install the wrong header set or omit needed files.
- Large `noinst_HEADERS` lists are maintenance-heavy and easy to desynchronize with directory contents.

## Test/Build Signals
- Effective signals are which headers end up installed or generated after `configure`.
- `SUBDIRS` selection controls whether docs/tests are built, so it strongly influences CI coverage.
