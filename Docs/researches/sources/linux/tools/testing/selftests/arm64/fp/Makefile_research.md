# Research: sources/linux/tools/testing/selftests/arm64/fp/Makefile

## Purpose
This Makefile builds arm64 floating-point, FPSIMD, SVE, SME, ZA, ZT, and vector-length selftests and extended stress/benchmark programs.

## Important APIs/Data Structures
It sets `top_srcdir`, adds `KHDR_INCLUDES`, declares `TEST_GEN_PROGS`, `TEST_GEN_PROGS_EXTENDED`, `TEST_PROGS_EXTENDED`, and `EXTRA_CLEAN`, and provides custom rules for nolibc or assembly-linked programs such as `fp-pidbench`, `fpsimd-test`, `sve-test`, `ssve-test`, `za-fork`, `za-test`, and `zt-test`.

## Control Flow
The common kselftest `lib.mk` handles normal build/install/run behavior. Custom rules link selected assembly tests with `asm-utils.o` or `rdvl.o`, and build `za-fork` as a static freestanding nolibc binary.

## Dependencies
It depends on arm64 toolchain support, kernel headers, local assembly support files, nolibc for selected tests, and the parent arm64 Makefile.

## Integration Points
The parent arm64 Makefile invokes this directory as the `fp` subtarget. The listed helper files in this work item support several generated programs.

## Risks
The Makefile references many sources outside this work item; changes to helper rules can affect multiple tests. Freestanding/static links are sensitive to missing helper symbols.

## Test/Build Signals
Successful build emits primary generated programs and extended stress/benchmark utilities. `EXTRA_CLEAN` removes helper objects.
