# Research: sources/llvm-project/libc/src/__support/OSUtil/baremetal/io.h

## Purpose
Declares baremetal vendor stdio hooks and the `write_to_stderr` utility.

## Important APIs/Data Structures
It forward-declares `struct __llvm_libc_stdio_cookie`, declares `__llvm_libc_stdio_read`, `__llvm_libc_stdio_write`, and `write_to_stderr`.

## Control Flow
There is no implementation flow in this header, but comments describe how vendors can wire cookies into `fopencookie` for stdin/stdout/stderr.

## Dependencies
It depends on LLVM libc `size_t` and `ssize_t` type headers, `cpp::string_view`, and config macros.

## Integration Points
Baremetal stdio and diagnostics include this header to share direct cookie I/O hooks.

## Risks
All three stdio cookies are expected externally even when unused. The ABI intentionally mirrors fopencookie signatures, so vendor mismatch breaks integration.

## Test/Build Signals
Link tests should validate all expected external symbols and compile tests should ensure signatures match `FILE` cookie use.
