# Research: sources/llvm-project/libc/config/linux/aarch64/headers.txt

## Purpose
Declares the public headers exported by the AArch64 Linux LLVM libc configuration.

## Important APIs/data structures
`TARGET_PUBLIC_HEADERS` includes broad C/POSIX/Linux headers such as arpa/inet, assert, complex, dirent, dlfcn, errno, fcntl, fenv, math, pthread, sched, signal, spawn, stdio, stdlib, sys/*, termios, threads, time, unistd, wchar, and wctype. Regex is appended conditionally.

## Control flow
The main list is assigned unconditionally. If `LLVM_LIBC_FULL_BUILD` and `LLVM_LIBC_ENABLE_EXPERIMENTAL_ENTRYPOINTS` are true, `libc.include.regex` is appended.

## Dependencies
Every header target must be available to the LLVM libc header-generation system. Experimental regex depends on the matching build flags and entrypoints.

## Integration points
Pairs with the AArch64 entrypoint list to define the installable or overlay header surface.

## Risks
Header exposure can outpace implementation or syscall support, especially around experimental regex and Linux-specific sys headers. Consumers may compile against APIs later removed by `exclude.txt`.

## Test/build signals
Generated-header builds, full-build packaging, and compile tests including each public header validate this file.
