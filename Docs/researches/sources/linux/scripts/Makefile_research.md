# Research: sources/linux/scripts/Makefile

## Purpose
This Makefile declares host tools and subdirectories under `scripts/` that support the kernel build.

## Important APIs/data structures
It uses Kbuild variables such as `hostprogs-always-*`, `hostprogs`, `targets`, `subdir-*`, `HOSTCFLAGS_*`, and `HOSTLDLIBS_*`. It declares tools like `kallsyms`, `recordmcount`, `sorttable`, `asn1_compiler`, `sign-file`, Rust doctest helpers, and tracepoint update tooling.

## Control flow
Kbuild reads this file through `scripts/Makefile.build`; selected host programs are built based on configuration symbols, per-object flags are applied, and selected subdirectories are recursed into.

## Dependencies
It depends on host compilers, libcrypto via `pkg-config` for `sign-file`, tools include headers, and architecture-specific include paths for ORC-enabled sorttable builds.

## Integration points
It is the central declaration point for build-time helper executables used by later stages such as module signing, kallsyms generation, tracing, and generated Rust target JSON.

## Risks
Missing host libraries or incorrect conditional flags can break early build tooling. Some targets are only built on demand, so failures may surface late.

## Test/build signals
Successful build produces the configured host tools under `scripts/`; demand-built targets such as `module.lds` should be generated when requested.
