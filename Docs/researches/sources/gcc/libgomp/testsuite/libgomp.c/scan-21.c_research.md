# Research: sources/gcc/libgomp/testsuite/libgomp.c/scan-21.c

## Purpose
Self-checking libgomp testsuite case for inscan reductions and `#pragma omp scan` ordering. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- The file relies mostly on plain scalar variables plus OpenMP directives; the critical API surface is the directive lowering itself.

## Control Flow
- The control path is mostly linear, with correctness determined by postcondition checks after the interesting OpenMP-enabled statements run.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `"scan-13.c"`.
- DejaGnu harness directives constrain execution/build mode: `/* { dg-require-effective-target size32plus } */`; `/* { dg-require-effective-target avx_runtime } */`; `/* { dg-additional-options "-O2 -fopenmp -fdump-tree-vect-details -msse2 -mno-sse3" } */`; `/* { dg-final { scan-tree-dump-times "vectorized \[2-6] loops" 2 "vect" } } */`.

## Integration Points
- Target gating matters here: the file is only meaningful when the requested runtime or ISA feature is available.

## Risks
- Extra compile options are part of the reproducer, so a toolchain change that ignores or reinterprets them can mask the original regression.

## Test/Build Signals
- Harness directives present: `/* { dg-require-effective-target size32plus } */`; `/* { dg-require-effective-target avx_runtime } */`; `/* { dg-additional-options "-O2 -fopenmp -fdump-tree-vect-details -msse2 -mno-sse3" } */`; `/* { dg-final { scan-tree-dump-times "vectorized \[2-6] loops" 2 "vect" } } */`.
