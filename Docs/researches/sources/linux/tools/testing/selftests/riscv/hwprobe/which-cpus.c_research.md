# Research: sources/linux/tools/testing/selftests/riscv/hwprobe/which-cpus.c

## Purpose
This file prints the CPUs matching requested RISC-V hwprobe key/value filters, using command-line pairs and an output CPU list.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `_GNU_SOURCE`, `help`, `print_cpulist`, `do_which_cpus`, `main`.

## Control Flow
Parses key/value filter pairs, calls riscv_hwprobe with WHICH_CPUS semantics into a cpu_set_t, and prints the matching CPU list.

## Dependencies
- headers `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<sched.h>`, `<unistd.h>`, `<assert.h>`, `"hwprobe.h"`, `"kselftest.h"`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
