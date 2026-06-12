# Research: sources/linux/tools/testing/selftests/powerpc/benchmarks/futex_bench.c

## Purpose
Measures raw futex syscall overhead by repeatedly issuing futex operations for a fixed iteration count.

## Important APIs/Data Structures
Defines `ITERATIONS`, a `futex` syscall macro, and `test_futex`, wrapped by `test_harness` in `main`.

## Control Flow
`test_futex` records time, loops over futex calls, computes elapsed cost, prints timing information, and returns through the harness.

## Dependencies
Depends on `__NR_futex`, `<linux/futex.h>`, `time.h`, `unistd.h`, and the PowerPC `utils.h` harness.

## Integration Points
Built as one benchmark binary under `benchmarks/Makefile` and contributes syscall-cost data.

## Risks
The benchmark may be optimized or scheduled differently across systems, and futex syscall numbers vary by ABI if headers are wrong.

## Test/Build Signals
Pass is harness success with printed futex timing. Build failures indicate missing futex definitions or harness includes.
