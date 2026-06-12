# Research: sources/linux/lib/raid6/Makefile

## Purpose

Defines how the RAID6 PQ library, generated tables, unrolled syndrome implementations, SIMD backends, and recovery backends are built.

## Important APIs and Data Structures

- Builds `raid6_pq.o` from core objects such as `algos.o`, `recov.o`, `tables.o`, and generated `int*.o`.
- Adds architecture objects for x86, Altivec, NEON, s390, LoongArch, and RISC-V.
- Defines host program `mktables` and AWK unroll rules.

## Control Flow

- Kbuild first builds `mktables`, generates `tables.c`, and uses `unroll.awk` to generate `int`, Altivec, vpermxor, NEON, and s390vx source variants.
- Architecture-specific CFLAGS add or remove FPU/vector options so SIMD code is built in suitable translation units.

## Dependencies

- Depends on Kbuild, AWK, the host C compiler for `mktables`, and architecture config symbols.
- Consumes `.uc` templates and source files in `lib/raid6`.

## Integration Points

- Controls which `raid6_calls` and `raid6_recov_calls` objects are available to `algos.c`.
- Enforces the build-time split between wrapper code and SIMD-enabled inner code.

## Risks

- Incorrect CFLAGS can emit vector instructions in wrapper code or fail to enable them in inner code.
- Generated source targets must stay synchronized with template files and `algos.c` declarations.

## Test and Build Signals

- Build signal is generated `tables.c` and unrolled objects appearing as expected.
- Runtime signal is `raid6_select_algo()` finding generation and recovery algorithms for the configured architecture.
