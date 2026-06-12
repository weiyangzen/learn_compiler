# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_syscall_linux_arm.inc

## Purpose
Implements raw Linux syscall dispatch for 32-bit ARM sanitizer runtimes using the ARM EABI syscall convention.

## Important APIs and Data Structures
Defines `SYSCALL(name)`, overloads `__internal_syscall` for zero through six arguments, uses variadic macro dispatch to expose `internal_syscall(...)`, and provides `internal_iserror`.

## Control Flow
The syscall number is placed in `r7`, arguments are placed in `r0` through `r5`, and `swi #0` enters the kernel. Return value is read from `r0`. The macro dispatcher selects the overload by argument count. `internal_iserror` treats values in the Linux negative errno range as errors and stores `-retval` when requested.

## Dependencies
The file depends on ARM register naming, inline assembly support, Linux `__NR_*` constants, and sanitizer typedefs. It is intended to be included only for Linux ARM builds.

## Integration Points
The sanitizer's low-level Linux runtime uses this include for direct syscalls before libc is safe or when libc interception would be inappropriate. It shares the same `internal_syscall`/`internal_iserror` interface as other architecture files.

## Risks
The ABI is sensitive to hard-coded registers and 32-bit truncation casts. Large or pointer-sized arguments must be represented correctly on ARM. Typo-level changes in the argument-count macro can route calls to the wrong overload. The comments mention avoiding errno clobbering; callers must continue using the returned internal errno.

## Test and Build Signals
Build signal is successful ARM Linux sanitizer compilation with inline asm. Runtime signals include allocator, signal, mmap, and threading behavior on ARM devices, plus tests that intentionally fail syscalls and verify error decoding.
