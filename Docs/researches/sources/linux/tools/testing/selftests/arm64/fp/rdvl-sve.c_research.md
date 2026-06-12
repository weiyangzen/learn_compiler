# Research: sources/linux/tools/testing/selftests/arm64/fp/rdvl-sve.c

## Purpose
Tiny helper executable that prints the current SVE vector length in bytes. It lets parent tests observe vector length across `exec()`.

## Important APIs/Data Structures
Calls `rdvl_sve()` declared in `rdvl.h` and writes the integer result to stdout.

## Control Flow
`main()` invokes the assembly routine, prints the result with `printf("%d\n", vl)`, and returns success.

## Dependencies
Depends on `rdvl.h`, `rdvl.S`, libc stdio, and runtime SVE availability on exercised paths.

## Integration Points
Used by `vec-syscfg.c` as the `rdvl_binary` for SVE default and inherited vector-length checks.

## Risks
No internal HWCAP guard exists. It is deliberately narrow, so any caller expecting richer diagnostics must handle errors externally.

## Test/Build Signals
Successful run emits exactly one integer line and exits 0.
