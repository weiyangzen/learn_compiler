# Research: sources/linux/tools/testing/selftests/riscv/mm/run_mmap.sh

## Purpose
This file runs mmap_default first and then mmap_bottomup under an unlimited stack rlimit.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: no public API; behavior is expressed by top-level script or build directives

## Control Flow
Executes mmap_default normally and mmap_bottomup under `ulimit -s unlimited`, failing fast if either program returns nonzero.

## Dependencies
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
