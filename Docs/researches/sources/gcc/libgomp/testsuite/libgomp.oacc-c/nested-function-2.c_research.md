# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c/nested-function-2.c

## Purpose
Further stresses nested-function decomposition for OpenACC by mixing nested functions with parameterized loop bounds, non-unit strides, and logical-or reductions used for bounds checking.

## Important APIs/Data Structures
Inside `main`, four nested helpers are defined: `test1`, `test2`, `test3`, and `test4`. `test2` through `test4` use local `a` and `b` 3D arrays plus reduction variable `l` to detect out-of-range iterations, with `test4` capturing outer-scope variables `p1` through `p9`.

## Control Flow
`test1` runs a simple collapsed loop fill. `test2` runs parameterized inclusive ranges with a logical-or reduction guarding writes; `test3` adds variable strides; `test4` repeats the stride-based case but sources parameters from outer lexical variables. Each helper computes an accelerator result in `a`, a host reference in `b`, compares reduction outcomes, then compares arrays. `main` calls all four helpers.

## Dependencies
Depends on GCC nested functions, OpenACC reductions and loop collapse, and builtin memory routines. The outer variables deliberately force closure-like capture through GCC's nested-function machinery.

## Integration Points
This file bridges front-end nested-function lowering with offloaded reduction handling and parameter capture. It is especially relevant for ensuring captured locals and passed parameters survive outlining into device code correctly.

## Risks
The combined use of nested functions, reductions, and captured outer locals makes failures harder to localize. It also assumes deterministic evaluation of the logical-or reduction across host and device paths.

## Test/Build Signals
Run-time success is based on repeated `__builtin_abort` checks comparing reduction flags and multidimensional array contents between accelerator and host computations.
