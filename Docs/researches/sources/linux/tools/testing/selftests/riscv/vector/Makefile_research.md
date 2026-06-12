# Research: sources/linux/tools/testing/selftests/riscv/vector/Makefile

## Purpose
This file builds RISC-V vector selftests and helper objects, including normal and nolibc exec-transition programs.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `TEST_GEN_PROGS := v_initval vstate_prctl vstate_ptrace validate_v_ptrace`, `TEST_GEN_PROGS_EXTENDED := vstate_exec_nolibc v_exec_initval_nolibc`, `TEST_GEN_LIBS := v_helpers.c sys_hwprobe.c`, `include ../../lib.mk`, `TEST_GEN_OBJ := $(patsubst %.c, $(OUTPUT)/%.o, $(TEST_GEN_LIBS))`, `EXTRA_CLEAN += $(TEST_GEN_OBJ)`.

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
- fork/ptrace/signal timing and child exit-code conventions must remain synchronized with assertions.

## Test/Build Signals
- TEST_GEN_PROGS := v_initval vstate_prctl vstate_ptrace validate_v_ptrace.
- TEST_GEN_PROGS_EXTENDED := vstate_exec_nolibc v_exec_initval_nolibc.
- TEST_GEN_LIBS := v_helpers.c sys_hwprobe.c.
- include ../../lib.mk.
- TEST_GEN_OBJ := $(patsubst %.c, $(OUTPUT)/%.o, $(TEST_GEN_LIBS)).
- EXTRA_CLEAN += $(TEST_GEN_OBJ).
