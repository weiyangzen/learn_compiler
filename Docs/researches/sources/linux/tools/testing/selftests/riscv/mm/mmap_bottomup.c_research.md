# Research: sources/linux/tools/testing/selftests/riscv/mm/mmap_bottomup.c

## Purpose
This file asserts that unlimited stack rlimit selects the bottom-up mmap layout helper result.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: no public API; behavior is expressed by top-level script or build directives

## Control Flow
Runs a single kselftest assertion around memory_layout(), with run_mmap.sh controlling stack rlimit for the bottom-up variant.

## Dependencies
- headers `<sys/mman.h>`, `<mmap_test.h>`, `"kselftest_harness.h"`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.

## Test/Build Signals
- kselftest cases/fixtures: `infinite_rlimit`.
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
