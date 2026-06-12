# Research: sources/linux/tools/include/nolibc/arch-riscv.h

## Purpose

`arch-riscv.h` implements RISC-V nolibc syscall wrappers and startup code for 32-bit and 64-bit RISC-V targets. It directly follows the Linux RISC-V syscall register ABI.

## Important APIs/Data Structures

The file defines `__nolibc_syscall0()` through `__nolibc_syscall6()` and a weak `_start()` entry point when runtime startup is included.

## Control Flow

Syscall macros place the syscall number in `a7`, arguments in `a0` through `a5`, execute `ecall`, and return `a0`. Startup initializes the global pointer using `lla gp, __global_pointer$` under `norelax`, passes the stack pointer in `a0`, calls `_start_c`, and runs the epilogue.

## Dependencies

The header includes `compiler.h` and `crt.h`. It depends on RISC-V inline assembly, the Linux RISC-V syscall convention, and assembler support for `.option push`, `.option norelax`, and `lla`.

## Integration Points

It integrates RISC-V with nolibc's generic syscall wrappers and no-libc process entry. Common nolibc APIs rely on these macros for all kernel interactions.

## Risks

Global-pointer initialization is required before C code that uses small-data addressing. Incorrect register constraints or omitted `gp` setup can produce failures before normal C execution begins.

## Test/Build Signals

Signals include riscv32 and riscv64 cross-compilation, startup smoke tests, syscall arity tests, and execution under emulator or hardware to confirm `gp` and stack pointer setup are correct.
