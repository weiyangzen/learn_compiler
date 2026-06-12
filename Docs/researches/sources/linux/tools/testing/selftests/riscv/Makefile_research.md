# Research: sources/linux/tools/testing/selftests/riscv/Makefile

## Purpose
This file is the top-level RISC-V selftest dispatcher that builds selected subdirectories only on riscv64 and skips unsupported LLVM or xfail combinations.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `ARCH ?= $(shell uname -m 2>/dev/null || echo not)`, `RISCV_SUBTARGETS ?= abi hwprobe mm sigreturn vector cfi`, `RISCV_SUBTARGETS :=`, `CFLAGS := -Wall -O2 -g`, `top_srcdir = $(realpath ../../../../)`, `CFLAGS += -I$(top_srcdir)/tools/testing/selftests/`, `CFLAGS += $(KHDR_INCLUDES)`.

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
- ARCH ?= $(shell uname -m 2>/dev/null || echo not).
- RISCV_SUBTARGETS ?= abi hwprobe mm sigreturn vector cfi.
- RISCV_SUBTARGETS :=.
- CFLAGS := -Wall -O2 -g.
- top_srcdir = $(realpath ../../../../).
- CFLAGS += -I$(top_srcdir)/tools/testing/selftests/.
