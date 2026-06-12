# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_syscall_linux_hexagon.inc

## Purpose
Implements raw Linux syscall dispatch for Hexagon sanitizer runtimes.

## Important APIs and Data Structures
Defines `SYSCALL(name)`, helper macros for splitting long long arguments, `__asm_syscall`, overloads of `__internal_syscall` for zero through six arguments, variadic `internal_syscall(...)` dispatch, and `internal_iserror`.

## Control Flow
The syscall number is placed in `r6`, arguments in `r0` through `r5`, and `trap0(#1)` enters the kernel. The inline assembly returns `r0` immediately through the `__asm_syscall` macro. Argument-count macros dispatch the public `internal_syscall` call to the correct overload. Error detection follows the Linux negative errno range.

## Dependencies
This include assumes Hexagon register names, the Linux Hexagon syscall ABI, GCC/Clang inline assembly, Linux syscall number constants, and sanitizer integer typedefs.

## Integration Points
It provides the same internal syscall interface as the other Linux architecture shims, letting shared sanitizer Linux code issue syscalls without libc wrappers.

## Risks
The long long splitting helper includes a likely typo-style reference in `__internal_syscall_LL_O` to `__SYSCALL_LL_E`; changes here should be checked against actual use. Architecture-specific register allocation is fragile and has limited coverage compared with mainstream targets. Error handling assumes Linux kernel return conventions.

## Test and Build Signals
Hexagon Linux compiler-rt builds are the primary syntax signal. Runtime validation should exercise basic sanitizer operations that call raw syscalls and verify that failed syscalls decode errno values correctly.
