# Research: sources/gcc/libgomp/testsuite/libgomp.c/doacross-6.c

## Purpose

Stress-tests `ordered doacross` dependencies across several loop shapes, including multi-dimensional iteration spaces, `collapse`, `lastprivate`, and `omp_cur_iteration` bookkeeping. The file is a runtime-correctness test: it uses shared arrays as dependency markers and aborts on any ordering violation.

## Important APIs/Data Structures
- Top-level state: int a[N], b[N / 16][8][4], c[N / 32][8][8], g[N / 16][8][6];; volatile int d, e;; volatile unsigned long long f;
- Primary OpenMP constructs: `parallel`, `for`, `atomic`, `ordered`, `single`
- OpenMP APIs used: `omp_cur_iteration`
- Local compile-time constants/macros: `#define N 256`, `#define A(n) int n;`, `#define B(n) A(n##0) A(n##1) A(n##2) A(n##3)`, `#define C(n) B(n##0) B(n##1) B(n##2) B(n##3)`, `#define D(n) C(n##0) C(n##1) C(n##2) C(n##3)`, `#define A(n) for (n = 4; n < 5; n++)`

## Control Flow
- `main` contains the core scenario directly, sets up inputs/runtime state, executes the OpenMP construct under test, and aborts if any postcondition fails.
- The execution path is pragma-driven: 11 OpenMP loop/task/offload region(s) shape the observable behavior and are the main control-flow edges the test is validating.

## Dependencies
- Dependency surface is intentionally narrow: standard C library support plus OpenMP runtime/compiler support for the constructs present in the file.

## Integration Points
- Integrated into the GCC `libgomp.c` testsuite; success depends on the compiler lowering the source construct into the expected libgomp/runtime behavior.

## Risks
- Most failures collapse to `abort`, so diagnosing regressions requires correlating the failing assertion with the surrounding pragma or runtime call sequence.
- The file is sensitive to subtle ordering/runtime-state regressions that may only appear under certain schedules, thread counts, or optimization levels.

## Test/Build Signals
- Runtime checks also use `abort`/`__builtin_abort` for fast failure on incorrect values, ordering, or thread/runtime state.
