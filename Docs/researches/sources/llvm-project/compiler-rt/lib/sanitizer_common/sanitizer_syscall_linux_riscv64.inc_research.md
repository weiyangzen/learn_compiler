# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_syscall_linux_riscv64.inc

## Purpose
Implements raw Linux syscall dispatch for RISC-V 64-bit sanitizer runtimes.

## Important APIs and Data Structures
Defines `SYSCALL(name)`, `INTERNAL_SYSCALL_CLOBBERS`, overloads `__internal_syscall` for zero through seven arguments, variadic dispatch through `internal_syscall(...)`, and `internal_iserror`.

## Control Flow
The syscall number is placed in `a7`, arguments in `a0` through `a6`, and `ecall` enters the kernel. The return value is read from `a0`. Macro helpers count arguments and concatenate the overload suffix. `internal_iserror` treats Linux negative errno return values as errors and optionally stores `-retval`.

## Dependencies
This file assumes RISC-V 64-bit Linux syscall ABI, compiler support for local register variables, Linux syscall number constants, and sanitizer typedefs. The comment documents that the ABI knowledge was sourced from kernel, glibc, and public discussion references.

## Integration Points
It provides the architecture-specific backend for sanitizer low-level Linux syscalls on riscv64, matching the same API used by other architecture include files.

## Risks
The ABI commentary notes limited formal documentation, so future ABI clarifications should be checked against this implementation. The clobber list is minimal (`memory`), making correctness dependent on compiler and ABI assumptions about caller-saved registers. Seven-argument overloads must match all actual sanitizer call sites.

## Test and Build Signals
RISC-V 64 Linux compiler-rt builds validate inline assembly. Runtime signals include sanitizer startup, mmap, file, signal, and thread operations on riscv64 and explicit tests for failing syscall errno decoding.
