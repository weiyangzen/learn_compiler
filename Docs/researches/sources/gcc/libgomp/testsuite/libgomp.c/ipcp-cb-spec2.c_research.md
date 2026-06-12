# Research: sources/gcc/libgomp/testsuite/libgomp.c/ipcp-cb-spec2.c

## Purpose

Tests interprocedural constant propagation into outlined OpenMP worker functions. These files rely on dump scanning as much as run-time behavior, ensuring that optimization passes specialize OpenMP helper kernels with compile-time constants.

## Important APIs/Data Structures
- Primary OpenMP constructs: `task`
- Backend/runtime symbols: `GOMP_task`

## Control Flow
- `main` orchestrates the test by calling: `test`.
- Helper routines or outlined test kernels: `test`.
- The execution path is pragma-driven: 1 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Testsuite gating/options: `/* { dg-options "-O3 -fopenmp -std=gnu99 -fdump-ipa-cp-details" } */`; `/* { dg-require-effective-target fopenmp } */`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- The important integration point is between OpenMP outlining and IPA constant-propagation dumps; a run-only pass would miss the optimization contract these files are asserting.

## Risks
- Part of the contract lives in testsuite dump scanning, so a binary that runs successfully can still represent a failed optimization or lowering check.

## Test/Build Signals
- Mode: `/* { dg-do run } */`
- Post-build verification: `/* { dg-final { scan-ipa-dump-not "Created callback edge" "cp" } } */`
- Build signal: successful compilation must expose libgomp internal scheduling entry points referenced through `libgomp_g.h`.
