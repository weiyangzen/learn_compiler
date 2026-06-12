# Research: sources/gcc/libgomp/testsuite/libgomp.c/declare-variant-4-gfx10-3-generic.c

## Purpose
Architecture-specific AMDGCN wrapper that compiles `declare-variant-4.h` for `gfx10-3-generic` and expects the offload dump to resolve `f()` to the corresponding gfx helper.

## Important APIs/Data Structures
This file relies more on runtime/library calls or harness directives than on explicit `#pragma omp` syntax in the body. Notable dependencies visible at the source level are declare-variant-4.h.

## Control Flow
The file has almost no runtime flow. It includes the shared variant header, compiles for one offload ISA, and relies on `dg-final scan-offload-tree-dump` checks to confirm symbol resolution.

## Dependencies
Source-level includes: declare-variant-4.h. Harness directives request: additional-options -Wno-deprecated-openmp; additional-options -foffload=amdgcn-amdhsa; additional-options -foffload=-march=gfx10-3-generic; additional-options "-foffload=-fdump-tree-optimized"; excess-errors "ld: error: unable to find library -lgomp|gcn mkoffload: fatal error". The file also depends on a sibling header that contains most of the variant table or validation logic.

## Integration Points
Integration is primarily with the GCC offload compilation pipeline: the test only passes when the offload front end, variant resolver, mkoffload toolchain, and dump scanner agree on the selected symbol.

## Risks
These wrappers are brittle to toolchain availability and dump-format changes: a correct runtime could still appear broken if offload multilibs or dump names change.

## Test/Build Signals
Harness/build directives: additional-options -Wno-deprecated-openmp; additional-options -foffload=amdgcn-amdhsa; additional-options -foffload=-march=gfx10-3-generic; additional-options "-foffload=-fdump-tree-optimized"; excess-errors "ld: error: unable to find library -lgomp|gcn mkoffload: fatal error". Final dump checks look for pattern `= gfx10_3_generic \\(\\);` in dump `optimized`. The dominant signal is compile/link plus offload dump inspection, not runtime output.
