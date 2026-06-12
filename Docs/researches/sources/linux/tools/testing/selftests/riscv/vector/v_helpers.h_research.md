# Research: sources/linux/tools/testing/selftests/riscv/vector/v_helpers.h

## Purpose
This file declares vector helper APIs for feature detection, vlen retrieval, and child test launching.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `is_xtheadvector_supported`, `is_vector_supported`, `get_vr_len`, `launch_test`.

## Control Flow
Provides declarations, constants, or inline helpers consumed by companion test C files; runtime control flow is in the includers.

## Dependencies
- headers `<stdbool.h>`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
