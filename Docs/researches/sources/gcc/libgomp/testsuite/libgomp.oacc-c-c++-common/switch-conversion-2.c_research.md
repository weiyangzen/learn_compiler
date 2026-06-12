# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/switch-conversion-2.c

## Purpose
Regression test for PR tree-optimization/85063, verifying that `-ftree-switch-conversion` does not break an in-kernel switch statement inside an OpenACC parallel region.

## Important APIs/Data Structures
Uses a single-element host array `n[1]` copied into and out of a `#pragma acc parallel` region. The substantive operation is a plain C `switch` on `m & 3`.

## Control Flow
`main` initializes `n[0]` to `3`, launches an OpenACC parallel region that performs the switch and writes the selected value back, then aborts unless the result is `1`. There are no helper functions or nested constructs.

## Dependencies
Depends on OpenACC parallel region support and the tree-switch-conversion optimization pass. It uses `<stdlib.h>` only for `abort`.

## Integration Points
This test links the middle-end switch-conversion transform with OpenACC offload outlining, ensuring the transformed control flow remains valid in device code rather than only on the host.

## Risks
Because the kernel is tiny, some optimizer bugs may disappear under aggressive inlining or constant propagation on certain targets. The test also only exercises one switch shape and one input value.

## Test/Build Signals
The main build signal is `dg-additional-options "-ftree-switch-conversion"`. Success is a normal exit; any wrong lowering triggers `abort()`.
