# Research: sources/gcc/libgomp/testsuite/libgomp.c/max_vf-2.c

## Purpose

Checks SIMD schedule lowering that depends on the target maximum vector factor (`max_vf`). These tests are mostly compile/link checks with tree-dump assertions, ensuring host and offload code paths thread the correct vector-width information through generated libgomp calls.

## Important APIs/Data Structures
- Primary OpenMP constructs: `target`

## Control Flow
- `main` contains the core scenario directly, sets up inputs/runtime state, executes the OpenMP construct under test, and aborts if any postcondition fails.
- Helper routines or outlined test kernels: `f`.
- The execution path is pragma-driven: 1 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Testsuite gating/options: `/* { dg-require-effective-target offload_target_any } */`; `/* { dg-options "-fopenmp -O2 -fdump-tree-omplower" } */`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- Touches the host/offload integration boundary, so it exercises front-end parsing, middle-end lowering, libgomp runtime setup, and an available offload plugin when the effective-target requirements are met.

## Risks
- Behavior is target-dependent; unsupported or partially configured offload environments can change whether the file runs, links only, or relies on fallback declarations.
- Part of the contract lives in testsuite dump scanning, so a binary that runs successfully can still represent a failed optimization or lowering check.

## Test/Build Signals
- Mode: `/* { dg-do link } */`
- Post-build verification: `{ dg-final { scan-tree-dump-times {omp simd safelen\(64\)} 1 "omplower" { target offload_target_amdgcn } } } */`
