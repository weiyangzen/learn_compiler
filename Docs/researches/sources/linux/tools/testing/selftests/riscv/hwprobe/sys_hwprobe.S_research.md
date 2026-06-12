# Research: sources/linux/tools/testing/selftests/riscv/hwprobe/sys_hwprobe.S

## Purpose
This file implements the raw riscv_hwprobe syscall wrapper in assembly.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `riscv_hwprobe syscall wrapper`, `ecall ABI`.

## Control Flow
Places the raw syscall number in the RISC-V syscall register, executes ecall, and returns to the C caller.

## Dependencies
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
