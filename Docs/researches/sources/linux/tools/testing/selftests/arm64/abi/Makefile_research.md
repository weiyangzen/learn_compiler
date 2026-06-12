# Research: sources/linux/tools/testing/selftests/arm64/abi/Makefile

## Purpose
This Makefile builds arm64 ABI selftests for hardware capability reporting, ptrace register sets, syscall ABI preservation, and TPIDR2 behavior.

## Important APIs/Data Structures
It declares `TEST_GEN_PROGS := hwcap ptrace syscall-abi tpidr2`, includes `../../lib.mk`, and adds explicit build rules for `syscall-abi` and `tpidr2`.

## Control Flow
The common kselftest Makefile builds normal C tests. `syscall-abi` depends on both C and assembly sources. `tpidr2` is built as a static freestanding nolibc binary to avoid libc managing TPIDR2.

## Dependencies
It depends on kselftest `lib.mk`, an arm64-capable compiler, kernel headers, `nolibc.h`, and `libgcc` for the freestanding TPIDR2 binary.

## Integration Points
The parent arm64 Makefile invokes this directory as the `abi` subtarget.

## Risks
Freestanding and architecture-specific builds are sensitive to compiler, linker, and header support. Cross-compile environments must provide compatible arm64 tools.

## Test/Build Signals
Successful build produces `hwcap`, `ptrace`, `syscall-abi`, and `tpidr2` in the output directory.
