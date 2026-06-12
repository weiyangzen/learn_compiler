# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vprop.c

## Purpose
Tests propagation of signed small-type values through nested OpenACC loops, especially where the outer loop decrements and an intermediate expression `x + y` feeds both vector-written and scalar-written positions.

## Important APIs/Data Structures
Macro `test(type)` generates `test_char` and `test_short`. Each uses a signed small-type outer induction variable `j`, inner vector induction variable `i`, and an array `b[100]` populated inside `_Pragma("acc parallel loop copyout (b)")`.

## Control Flow
The generated function iterates `j` from `0` down to `-4`, computes `c = x + y` with both operands `-1`, fills a twenty-element slice of `b` in a vector loop, and also writes one extra scalar element `b[5-j]`. After the region, it asserts every slot equals `-2`. `main` runs the char and short variants.

## Dependencies
Depends on correct lowering of signed small-width induction variables and scalar temporaries within OpenACC loop nests. Uses only `<assert.h>`.

## Integration Points
Useful for catching miscompilations where signed promotion or decremented loop variables are mishandled during offload outlining or vectorization.

## Risks
The final array pattern is uniform, which makes it less sensitive to some indexing mistakes than a varying-value pattern would be. It also tests only two signed types.

## Test/Build Signals
This is a run-time assertion test. Success requires every element of `b` to be `-2` in both generated variants.
