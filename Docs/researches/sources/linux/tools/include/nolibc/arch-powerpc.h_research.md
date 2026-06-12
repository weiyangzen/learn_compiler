# Research: sources/linux/tools/include/nolibc/arch-powerpc.h

## Purpose

`arch-powerpc.h` provides PowerPC nolibc syscall wrappers and startup code for 32-bit and 64-bit PowerPC. It maps the generic nolibc syscall interface onto the PowerPC `sc` ABI and handles ELFv2 TOC setup.

## Important APIs/Data Structures

The file defines `_NOLIBC_SYSCALL_CLOBBERLIST`, `__nolibc_syscall0()` through `__nolibc_syscall6()`, a 32-bit GCC workaround redefining `__no_stack_protector`, and a weak `_start()` entry point.

## Control Flow

Syscall wrappers put the syscall number in `r0`, arguments in `r3` through `r8`, execute `sc`, branch over error handling if the summary overflow bit is clear, and negate `r3` on error. Startup optionally initializes `r2` for ELFv2 TOC/GOT on powerpc64, passes the stack pointer in `r3`, creates an initial stack frame, and branches to `_start_c`.

## Dependencies

The header includes `compiler.h` and `crt.h`. It depends on PowerPC inline assembly, condition register behavior, `_CALL_ELF` for ABI selection, and compiler handling of stack-protector attributes.

## Integration Points

It integrates PowerPC targets with nolibc's common syscall and runtime layers. The startup code is the bridge between kernel process entry and nolibc's C runtime setup.

## Risks

Error detection depends on condition register semantics after `sc`. The ELFv2 TOC setup is essential for 64-bit global addressing. The 32-bit GCC stack-protector workaround is compiler-version sensitive.

## Test/Build Signals

Signals include ppc32 and ppc64 cross-builds, ELFv1/ELFv2 startup tests where applicable, syscall success and errno-path tests, and checks with GCC and Clang for the stack-protector path.
