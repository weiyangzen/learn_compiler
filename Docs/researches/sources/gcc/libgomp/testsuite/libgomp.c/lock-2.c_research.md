# Research: sources/gcc/libgomp/testsuite/libgomp.c/lock-2.c

## Purpose

Checks lock and nested-lock semantics, including test-and-set behavior, nesting depth, and interaction with tasks or parallel regions. The file is a precise runtime API test rather than a numerical kernel.

## Important APIs/Data Structures
- Primary OpenMP constructs: `parallel`, `task`, `taskwait`
- OpenMP APIs used: `omp_nest_lock_t`, `omp_init_nest_lock`, `omp_test_nest_lock`, `omp_unset_nest_lock`, `omp_destroy_nest_lock`

## Control Flow
- `main` contains the core scenario directly, sets up inputs/runtime state, executes the OpenMP construct under test, and aborts if any postcondition fails.
- The execution path is pragma-driven: 2 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Headers: `<omp.h>`, `<stdlib.h>`

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- The file is sensitive to subtle ordering/runtime-state regressions that may only appear under certain schedules, thread counts, or optimization levels.

## Test/Build Signals
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.
