# Research: sources/linux/tools/testing/selftests/arm64/fp/fp-pidbench.S

## Purpose
This freestanding assembly benchmark measures syscall overhead for `getpid()` before and after using SVE, and while executing an SVE instruction per syscall.

## Important APIs/Data Structures
It defines a `test_loop` macro using `CNTVCT_EL0` cycle counter reads, `__NR_getpid`, `svc #0`, and print helpers from `asm-utils.S` via `assembler.h`.

## Control Flow
`_start` prints the iteration count, runs a no-SVE loop, checks SVE support via `ID_AA64PFR0_EL1`, prints the SVE vector length with `rdvl`, runs after one SVE use, runs with `rdvl` before every syscall, runs a final no-SVE-after-SVE loop, then exits with `__NR_exit`.

## Dependencies
It depends on arm64 system registers, SVE instruction support for SVE paths, raw syscall ABI, and utility routines linked from `asm-utils.o`.

## Integration Points
The FP Makefile builds it as `TEST_GEN_PROGS_EXTENDED := fp-pidbench` with `-nostdlib`.

## Risks
It is a benchmark, so values are environment-sensitive. SVE support detection is done in assembly through feature registers rather than auxv, and may not be portable to constrained environments.

## Test/Build Signals
Successful output includes cycle-count lines for each benchmark phase. Systems without SVE print a support message and exit after the baseline.
