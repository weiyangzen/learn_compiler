# Research: sources/linux/tools/testing/selftests/breakpoints/Makefile

## Purpose
This Makefile builds the breakpoint selftests appropriate for the host or requested architecture.

## Important APIs/data structures
- Normalizes `ARCH` from `uname -m`, mapping i386/x86_64 variants to `x86`.
- Always builds `step_after_suspend_test`.
- Adds `breakpoint_test` on x86 and `breakpoint_test_arm64` on arm64/aarch64.
- Includes the common kselftest `../lib.mk`.

## Control flow
Make evaluates architecture normalization, conditionally appends test programs to `TEST_GEN_PROGS`, then delegates compile/install/run rules to `lib.mk`.

## Dependencies
The file depends on kselftest make infrastructure, architecture naming conventions, and the listed C files.

## Integration points
It integrates the breakpoints directory with top-level `make kselftest` and targeted `make -C tools/testing/selftests/breakpoints` builds.

## Risks
- Architecture detection is simple and can miss cross-build setups if `ARCH` is not supplied correctly.
- Only x86 and arm64 get architecture-specific breakpoint tests.

## Test/build signals
Build signal is the expected binaries appearing under the output directory for the selected architecture. Runtime signal comes from kselftest execution of those generated programs.
