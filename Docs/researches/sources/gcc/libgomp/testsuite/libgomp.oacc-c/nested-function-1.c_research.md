# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c/nested-function-1.c

## Purpose
Exercises GCC nested-function decomposition in the presence of OpenACC parallel loops, focusing on collapsed loop nests inside locally defined helper functions.

## Important APIs/Data Structures
Defines two nested functions inside `main`, `test1` and `test2`, each operating on local multidimensional arrays and using `#pragma acc parallel` with collapsed loops (`collapse(4 - 1)` and `collapse(3)`).

## Control Flow
`test1` zeroes a `4x7x8` array, fills a sub-cuboid with `i + j + k` on the accelerator, and verifies the written region. `test2` similarly fills a `4x4x4` array with `1` under a collapsed three-deep loop. `main` calls both nested functions and returns.

## Dependencies
Depends on GCC nested functions, `__builtin_memset`, `__builtin_abort`, and OpenACC loop-collapse lowering. The file specifically targets `gcc/tree-nested.c` behavior according to its comment.

## Integration Points
Tests interaction between lexical parent-frame capture for nested functions and offloaded loop outlining. It helps ensure nested-function decomposition does not corrupt local array addresses or collapsed-loop bounds.

## Risks
Nested functions are a GCC extension, so this test is inherently compiler-specific. It also covers only stack-local arrays and simple loop bodies.

## Test/Build Signals
No special `dg-*` directives are present beyond default run behavior. Success is host-side verification after each nested function's accelerator region completes.
