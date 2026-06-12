# Research: sources/linux/tools/testing/selftests/signal/current_stack_pointer.h

## Purpose
This header provides a portable `sp` register variable for reading the current stack pointer in signal tests.

## Important APIs/data structures
- Declares `register unsigned long sp asm(...)` with architecture-specific stack pointer register names.
- Covers alpha, arm, arm64, csky, m68k, mips, riscv, i386, loongarch64, powerpc, s390x, sh, x86_64, and xtensa.
- Emits a preprocessor error for unsupported architectures.

## Control flow
There is no runtime control flow. The preprocessor selects the correct register binding at compile time.

## Dependencies
The header depends on GCC-style named register variables and correct architecture predefines.

## Integration points
`sas.c` includes this header to verify that a SIGUSR1 handler is running on the alternate signal stack.

## Risks
Unsupported architectures fail at compile time. Compiler behavior around global register variables can be sensitive, so only simple stack-pointer reads should use this header.

## Test/build signals
Build signal is successful compilation of `sas` on a supported architecture. Runtime signal is `sas` confirming `sp` falls within the mapped signal stack.
