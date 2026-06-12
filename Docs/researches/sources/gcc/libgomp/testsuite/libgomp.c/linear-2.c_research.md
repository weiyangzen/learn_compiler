# Research: sources/gcc/libgomp/testsuite/libgomp.c/linear-2.c

## Purpose

Stress-tests the `linear` clause across different integer types, schedules, and step sizes. Each helper function runs a parallel loop whose per-iteration linear induction must advance exactly as specified, and the test validates both returned induction values and memory writes.

## Important APIs/Data Structures
- Top-level state: int a[256];
- Primary OpenMP constructs: `parallel`
- Local compile-time constants/macros: `#define TEST(x) \`

## Control Flow
- `main` orchestrates the test by calling: `f1` -> `f2` -> `f3` -> `f4` -> `f5` -> `f6` -> `f7` -> `f8` -> `f9` -> `f10` -> `f11` -> `f12` -> `f13` -> `f14` -> `f15` -> `f16` -> `f17` -> `f18`.
- Helper routines or outlined test kernels: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `f10`, `f11`, `f12`.
- The execution path is pragma-driven: 18 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Testsuite gating/options: `/* { dg-additional-options "-msse2" { target sse2_runtime } } */`; `/* { dg-additional-options "-mavx" { target avx_runtime } } */`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- The file is sensitive to subtle ordering/runtime-state regressions that may only appear under certain schedules, thread counts, or optimization levels.

## Test/Build Signals
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.
