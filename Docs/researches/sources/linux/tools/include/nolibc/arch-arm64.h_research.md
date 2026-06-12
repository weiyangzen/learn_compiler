# Research: sources/linux/tools/include/nolibc/arch-arm64.h

## Purpose

`arch-arm64.h` provides AArch64 nolibc syscall wrappers and process startup code. It implements direct Linux syscalls using the ARM64 register ABI.

## Important APIs/Data Structures

The exported macro API is `__nolibc_syscall0()` through `__nolibc_syscall6()`. The runtime path defines a weak `_start()` entry point unless `NOLIBC_NO_RUNTIME` is set.

## Control Flow

Syscall macros bind the syscall number to `x8`, arguments to `x0` through `x5`, execute `svc #0`, and return the result from `x0`. Startup moves the initial stack pointer to `x0`, calls `_start_c`, and then invokes the nolibc entrypoint epilogue.

## Dependencies

The file includes `compiler.h` and `crt.h`. It depends on ARM64 inline assembly, register-variable support, and the Linux ARM64 syscall convention.

## Integration Points

It is selected by the generic nolibc architecture dispatch for ARM64 builds. Higher-level nolibc functions rely on these macros for all system calls and on `_start()` for no-libc executable startup.

## Risks

Register constraints must preserve argument registers exactly as the syscall ABI expects. The wrappers return raw kernel syscall results; higher layers must translate negative errno values where needed.

## Test/Build Signals

Signals include AArch64 cross-compilation of nolibc, header syntax checks, syscall smoke tests, and startup tests confirming `_start_c` receives the initial stack pointer.
