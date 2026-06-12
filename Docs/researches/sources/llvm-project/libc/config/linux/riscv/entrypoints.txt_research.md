# Research: sources/llvm-project/libc/config/linux/riscv/entrypoints.txt

## Purpose
Defines the RISC-V Linux LLVM libc entrypoint surface.

## Important APIs/data structures
The file sets libc, libm, and combined entrypoint lists. It covers ctype, dlfcn, errno, fcntl, poll, sched, string, strings, inttypes, stdbit, stdlib, stdio, Linux syscalls, termios, unistd, wchar/wctype, malloc, complex/fenv/math, `_Float16`, `_Float128`, bfloat16, stdfix, and conditional experimental regex.

## Control flow
CMake builds grouped lists, includes conditionals for architecture/type feature support, and leaves some entries commented as TODO or compatibility notes.

## Dependencies
Depends on RISC-V-compatible libc source targets, syscall support, floating-type feature macros, and experimental build flags.

## Integration points
Feeds final RISC-V Linux libc symbol aggregation and is pruned by `exclude.txt` for syscall or RV32-specific limitations.

## Risks
RISC-V has both 32-bit and 64-bit differences; `clock_settime` removal for RV32 in the exclude file shows target-width sensitivity. Large floating-point and fixed-point surfaces increase build drift risk.

## Test/build signals
RISC-V full builds, RV32/RV64 matrix builds, syscall checks, math tests, and experimental-regex builds validate this file.
