# Research: sources/linux/tools/testing/selftests/riscv/mm/mmap_test.h

## Purpose
This file provides the shared RISC-V mmap layout probe that maps one page and compares the returned address with DEFAULT_MAP_WINDOW.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `_TESTCASES_MMAP_TEST_H`, `TOP_DOWN`, `BOTTOM_UP`, `PROT`, `FLAGS`, `memory_layout`.

## Control Flow
Provides declarations, constants, or inline helpers consumed by companion test C files; runtime control flow is in the includers.

## Dependencies
- headers `<sys/mman.h>`, `<sys/resource.h>`, `<stddef.h>`, `<strings.h>`, `"kselftest_harness.h"`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
