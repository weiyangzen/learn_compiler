# Research: sources/llvm-project/libc/config/linux/riscv/headers.txt

## Purpose
Declares public headers for RISC-V Linux LLVM libc.

## Important APIs/data structures
The header list includes broad C/POSIX/Linux coverage: arpa/inet, assert, complex, dirent, dlfcn, errno, fcntl, fenv, math, pthread, sched, signal, spawn, stdio, stdlib, sys headers, termios, threads, time, unistd, wchar, and wctype. Regex is conditional.

## Control flow
The base list is unconditional. `libc.include.regex` is appended only when full build and experimental entrypoints are enabled.

## Dependencies
Depends on corresponding include targets and on entrypoint availability after RISC-V exclusions.

## Integration points
Defines the public include surface for RISC-V Linux and coordinates with `entrypoints.txt` and `exclude.txt`.

## Risks
Header exposure can exceed final symbol availability if exclusions remove matching functions. RISC-V 32-bit behavior may differ from the shared header surface.

## Test/build signals
Generated header builds, RISC-V compile tests, and experimental-regex builds are the direct signals.
