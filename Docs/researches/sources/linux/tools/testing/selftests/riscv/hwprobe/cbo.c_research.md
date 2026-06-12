# Research: sources/linux/tools/testing/selftests/riscv/hwprobe/cbo.c

## Purpose
This file validates RISC-V cache-block operation hwprobe reporting and instruction behavior for Zicbop, Zicbom, Zicboz, and privileged cbo.inval cases.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `_GNU_SOURCE`, `MK_CBO`, `MK_PREFETCH`, `cbo_insn`, `prefetch_insn`, `fault_handler`, `cbo_inval`, `cbo_clean`, `cbo_flush`, `cbo_zero`, `prefetch_i`, `prefetch_r`, `prefetch_w`, `test_no_cbo_inval`, ...

## Control Flow
Parses optional test selection, installs fault handlers for privileged or faulting instructions, probes block sizes with riscv_hwprobe over a CPU set, runs selected CBO/prefetch instruction tests, and checks CPU sets that should not report unsupported extensions.

## Dependencies
- headers `<stdbool.h>`, `<stdint.h>`, `<string.h>`, `<sched.h>`, `<signal.h>`, `<assert.h>`, `<linux/compiler.h>`, `<linux/kernel.h>`, `<asm/ucontext.h>`, `<getopt.h>`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
