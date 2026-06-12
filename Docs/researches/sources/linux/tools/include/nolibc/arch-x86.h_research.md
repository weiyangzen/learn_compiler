# Research: sources/linux/tools/include/nolibc/arch-x86.h

## Purpose

`arch-x86.h` provides x86 nolibc syscall glue for i386 and x86-64, plus x86-specific startup assembly and optimized string/memory primitives.

## Important APIs and Data Structures

The central APIs are `__nolibc_syscall0()` through `__nolibc_syscall6()`, `_start()`, and architecture-provided `memmove()`, `memcpy()`, and `memset()` guarded by `NOLIBC_ARCH_HAS_*`. i386 uses `int $0x80` with arguments in `ebx`, `ecx`, `edx`, `esi`, `edi`, and `ebp`; x86-64 uses `syscall` with arguments in `rdi`, `rsi`, `rdx`, `r10`, `r8`, and `r9`.

## Control Flow

The file splits on `__x86_64__`. i386 syscall wrappers preserve the syscall number in `eax`, use a stack dance for the sixth argument in `ebp`, and define `__ARCH_WANT_SYS_OLD_SELECT`. x86-64 wrappers issue `syscall` and declare `rcx` and `r11` clobbers. Runtime startup zeroes the initial frame pointer, passes the initial stack to `_start_c()`, and never returns.

## Dependencies

The header depends on `compiler.h` for entrypoint and stack-protector attributes and `crt.h` for common runtime startup. It also assumes compiler support for fixed-register inline assembly constraints.

## Integration Points

`arch.h` selects this file for i386-compatible and x86-64 targets. All nolibc syscall wrappers use the `__nolibc_syscallN()` macros, and `string.h` suppresses generic memory functions when the x86 implementations are present.

## Risks

The i386 six-argument path manipulates `%ebp` and stack layout directly, so compiler assumptions and frame-pointer options matter. x86-64 requires exact clobbers for the syscall instruction. Memory primitive overrides must remain compatible with libgcc and freestanding builds.

## Test and Build Signals

Signals include 32-bit and 64-bit nolibc selftest builds, syscall smoke tests, select fallback coverage on i386, static binary startup checks, and string/memory tests that verify overlap, alignment, and zero-length cases.
