# Research: sources/gcc/libvtv/testsuite/Makefile.am

## Purpose
This Automake fragment sets up the top-level `libvtv` testsuite as a DejaGNU-driven test directory. It does not enumerate tests directly; instead it provides the small amount of metadata needed for generated `Makefile.in` rules and DejaGNU execution.

## Important APIs/Data Structures
- The key build variables are `AUTOMAKE_OPTIONS = foreign dejagnu`, `gcc_version`, `EXPECT`, `_RUNTEST`, and `RUNTEST`.
- The notable external hook is `@get_gcc_base_ver@`, which is expanded by configure to compute the GCC version used by the testsuite environment.

## Control Flow
The file has almost no procedural logic: it declares DejaGNU mode, derives `gcc_version`, then resolves local `expect` and `runtest` helpers when a just-built copy exists and otherwise falls back to the host tools.

## Dependencies
It depends on Automake's DejaGNU support, GCC configure substitutions, and the standard `expect` / `runtest` toolchain.

## Integration Points
This file is the source template for `testsuite/Makefile.in`, which in turn drives `make check` for the `libvtv.cc`, `libvtv.mt.cc`, and related DejaGNU directories.

## Risks
- Because it is intentionally minimal, most behavior is hidden in generated `Makefile.in` and DejaGNU `.exp` files rather than here.
- Correct execution depends on configure-time substitutions like `@get_gcc_base_ver@`; the file is not meaningful in isolation.

## Test/Build Signals
The meaningful signal is the generated `Makefile.in`/`site.exp` path and a working `make check` invocation that can locate `expect` and `runtest`.
