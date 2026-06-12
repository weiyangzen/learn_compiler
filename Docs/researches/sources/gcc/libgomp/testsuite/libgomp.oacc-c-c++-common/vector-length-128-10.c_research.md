# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-length-128-10.c

## Purpose
Checks that a `vector_length(128)` parallel region handles multiple scalar reductions correctly inside a vector loop.

## Important APIs/Data Structures
Uses arrays `a`, `b`, `c`, plus scalar reductions `unsigned int res` and `unsigned long long res2`. The key directives are `#pragma acc parallel vector_length(128) reduction(+:res, res2)` and `#pragma acc loop vector reduction(+:res, res2)`.

## Control Flow
`main` initializes the inputs, sets both reduction variables to `1`, runs the vector loop accumulating parity of `a[i] + b[i]`, then checks both reductions equal `478`. The output array `c` is declared but unused, so the focus is purely reduction correctness.

## Dependencies
Depends on OpenACC reduction lowering for mixed-width integer types. Unlike the other 128-vector tests, it is not restricted to an NVIDIA-only target in the harness directives shown here.

## Integration Points
Targets the combination of explicit vector length and vector-loop reduction privatization/combination. It is useful for ensuring reduction handling does not regress when vector width is widened.

## Risks
Because the body is simple and the expected sum is fixed, some scheduling bugs could still pass if they deterministically over- or under-count in a compensating way across both reductions. The unused `c` array also means copy clauses are not being tested here.

## Test/Build Signals
This is a run-time `abort`-based test. Success is both reduction results reaching the exact expected value under the widened vector configuration.
