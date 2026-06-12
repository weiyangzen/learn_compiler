# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/atomic-21.c

## Purpose
Checks that atomic compare equality for floating-point and long-double values is performed on object representations rather than naive arithmetic equality when signed zero or padding matters. It targets subtle correctness issues in compare-style atomic lowering.

## Important APIs / Data Structures
The file uses globals `double d` and `long double ld`, builtin helpers such as `__builtin_copysign`, `__builtin_memcmp`, `__builtin_memset`, and OpenMP `atomic compare`, `atomic read`, and `atomic write`. There are no custom structs.

## Control Flow
`main` first constructs negative zero values and compares their representations to the zero-initialized globals. When the representations differ, it runs atomic compare operations that should treat `+0` and `-0` as distinct at the representation level, then repeats the pattern for `long double`, including a padding-clearing note after an `atomic write`.

## Dependencies
It depends on compiler builtins for representation inspection and on OpenMP atomic compare support. No external headers are included because the test relies on builtin names directly.

## Integration Points
This file deepens the atomic-compare coverage from `atomic-19.c` and `atomic-20.c` by testing representation-sensitive equality rather than just algebraic results. It is especially relevant for runtimes/compilers implementing compare atomics through library helpers or expanded compare loops.

## Risks
Representation and padding behavior are target-dependent, which is why the test first checks whether the relevant bit patterns differ before enforcing the stronger expectation. Implementations that compare floating values numerically instead of bytewise normalized representation would fail this case.

## Test / Build Signals
The comments explicitly state the intended semantics around `memcmp` and `__builtin_clear_padding`. It is a run test with targeted conditional checks rather than a blanket always-on assertion.
