# Research: sources/linux/tools/testing/selftests/riscv/hwprobe/Makefile

## Purpose
This file builds RISC-V hwprobe selftests for generic probing, CBO behavior, and CPU-set selection.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `CFLAGS += -I$(top_srcdir)/tools/include`, `TEST_GEN_PROGS := hwprobe cbo which-cpus`, `include ../../lib.mk`.

## Control Flow
Defines kselftest targets and compiler/linker flags, then delegates common build/run/install behavior to the nearest kselftest lib.mk.

## Dependencies
- kselftest `../lib.mk`/`../../lib.mk` include flow when present.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.
- included by `make -C tools/testing/selftests` or subdirectory selftest builds through lib.mk.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.

## Test/Build Signals
- CFLAGS += -I$(top_srcdir)/tools/include.
- TEST_GEN_PROGS := hwprobe cbo which-cpus.
- include ../../lib.mk.
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
