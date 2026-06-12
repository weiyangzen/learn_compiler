# Research: sources/llvm-project/libc/config/linux/arm/headers.txt

## Purpose
Declares public headers for ARM Linux LLVM libc.

## Important APIs/data structures
`TARGET_PUBLIC_HEADERS` includes complex, cpio, ctype, errno, fenv, float, inttypes, malloc, math, search, setjmp, stdbit, stdckdint, stdint, stdlib, string, strings, uchar, wchar, wctype, and `sys_personality`. `sys_epoll` is commented out.

## Control flow
The main list is unconditional; regex is appended only under full-build plus experimental-entrypoint flags.

## Dependencies
Depends on corresponding header targets and on ARM entrypoints for API availability.

## Integration points
This file defines the visible include surface for ARM Linux builds and coordinates with disabled epoll entrypoints.

## Risks
Disabled epoll headers and entrypoints mean ARM consumers get a smaller Linux API surface than other architectures. Experimental regex may expose unstable coverage.

## Test/build signals
Header generation, ARM compile tests, and experimental-regex builds validate the list.
