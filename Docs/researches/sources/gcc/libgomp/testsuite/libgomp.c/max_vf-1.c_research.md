# Research: sources/gcc/libgomp/testsuite/libgomp.c/max_vf-1.c

## Purpose

Checks SIMD schedule lowering that depends on the target maximum vector factor (`max_vf`). These tests are mostly compile/link checks with tree-dump assertions, ensuring host and offload code paths thread the correct vector-width information through generated libgomp calls.

## Important APIs/Data Structures
- Top-level state: int a[N], b[N], c[N];
- Primary OpenMP constructs: `target`, `declare`, `parallel`, `end`
- Backend/runtime symbols: `GOMP_MAX_VF`
- Local compile-time constants/macros: `#define N 1024`

## Control Flow
- `main` contains the core scenario directly, sets up inputs/runtime state, executes the OpenMP construct under test, and aborts if any postcondition fails.
- Helper routines or outlined test kernels: `f2`, `f3`.
- The execution path is pragma-driven: 4 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Testsuite gating/options: `/* { dg-require-effective-target offload_target_any } */`; `/* { dg-options "-fopenmp -O2 -fdump-tree-ompexp -foffload=-fdump-tree-optimized" } */`; `{ dg-additional-options "-msse2 -mno-avx" { target { x86_64-*-* i?86-*-* } } } */`; `// { dg-additional-options "-Wno-deprecated-openmp" }`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.

## Risks
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.
- Part of the contract lives in testsuite dump scanning, so a binary that runs successfully can still represent a failed optimization or lowering check.

## Test/Build Signals
- Mode: `/* { dg-do link } */`
- Post-build verification: `{ dg-final { scan-tree-dump-times {GOMP_MAX_VF} 2 "ompexp" { target { x86_64-*-* i?86-*-* } } } } */`; `{ dg-final { scan-tree-dump-times {__builtin_GOMP_parallel_loop_nonmonotonic_dynamic \(.*, D\.[0-9]*, 0\);} 1 "ompexp" { target { x86_64-*-* i?86-*-* } } } } */`; `{ dg-final { only_for_offload_target amdgcn-amdhsa scan-offload-tree-dump-times {__builtin_GOMP_parallel_loop_nonmonotonic_dynamic \(.*, 64, 0\);} 1 "optimized" { target offload_target_amdgcn } } }`; `{ dg-final { only_for_offload_target nvptx-none scan-offload-tree-dump-times {__builtin_GOMP_parallel_loop_nonmonotonic_dynamic \(.*, 7, 0\);} 1 "optimized" { target offload_target_nvptx } } } */`
- Build signal: successful compilation must expose libgomp internal scheduling entry points referenced through `libgomp_g.h`.
