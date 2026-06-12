# Research: sources/gcc/libgomp/testsuite/libgomp.c/loop-22.c

## Purpose

Exercises low-level libgomp loop scheduling entry points such as `GOMP_loop_*` and `GOMP_parallel_loop_*`. The file validates that the runtime covers exactly the intended iteration set for the chosen bounds, increment, and schedule, which protects compiler-lowering and runtime scheduling integration.

## Important APIs/Data Structures
- Top-level state: signed char v[5][7][9][21][4][42][3];; volatile int zero = 0, one = 1, two = 2, three = 3;; volatile int five = 5, seven = 7, nine = 9, eleven = 11;
- Primary OpenMP constructs: `teams`, `distribute`

## Control Flow
- `main` contains the core scenario directly, sets up inputs/runtime state, executes the OpenMP construct under test, and aborts if any postcondition fails.
- The execution path is pragma-driven: 36 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Dependency surface is intentionally narrow: standard C library support plus OpenMP runtime/compiler support for the constructs present in the file.

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.
- By calling `GOMP_loop_*` directly, the file sits at the same boundary the compiler-generated outlined loops use, which makes it a direct integration test for loop partitioning APIs.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- The file is sensitive to subtle ordering/runtime-state regressions that may only appear under certain schedules, thread counts, or optimization levels.

## Test/Build Signals
- Mode: `/* { dg-do run } */`
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.
