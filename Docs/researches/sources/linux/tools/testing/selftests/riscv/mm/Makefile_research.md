# Research: sources/linux/tools/testing/selftests/riscv/mm/Makefile

## Purpose
This file builds RISC-V mmap layout tests and registers run_mmap.sh as the test program.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `CFLAGS += -std=gnu99 -I.`, `TEST_GEN_FILES := mmap_default mmap_bottomup`, `TEST_PROGS := run_mmap.sh`, `include ../../lib.mk`.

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
- CFLAGS += -std=gnu99 -I..
- TEST_GEN_FILES := mmap_default mmap_bottomup.
- TEST_PROGS := run_mmap.sh.
- include ../../lib.mk.
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
