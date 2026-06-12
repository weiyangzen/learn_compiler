# Research: sources/linux/tools/testing/selftests/riscv/sigreturn/sigreturn.c

## Purpose
This file tests that vector register state is restored across signal return and can be intentionally changed by editing the signal frame.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `RISCV_V_MAGIC`, `DEFAULT_VALUE`, `SIGNAL_HANDLER_OVERRIDE`, `simple_handle`, `vector_override`, `vector_sigreturn`.

## Control Flow
Installs signal handlers, writes known vector values, raises a signal, optionally edits the vector context in ucontext, and verifies post-sigreturn register restoration or override.

## Dependencies
- headers `<signal.h>`, `<stdio.h>`, `<stdlib.h>`, `<ucontext.h>`, `<linux/ptrace.h>`, `"kselftest_harness.h"`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.
- fork/ptrace/signal timing and child exit-code conventions must remain synchronized with assertions.

## Test/Build Signals
- kselftest cases/fixtures: `vector_restore`, `vector_restore_signal_handler_override`.
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
