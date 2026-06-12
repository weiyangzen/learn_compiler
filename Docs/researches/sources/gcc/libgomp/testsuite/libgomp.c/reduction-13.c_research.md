# Research: sources/gcc/libgomp/testsuite/libgomp.c/reduction-13.c

## Purpose
Self-checking libgomp testsuite case for reduction privatization and final-value checks, parallel-team creation and clause semantics. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp parallel for reduction(+:x[-1:p1 + 1][:p2], z[t + 2:p3]) reduction(*:y[-s:p4]) reduction(|:a[s + 3:p5]) reduction(&:w[s + 1:p6 - 1][t:p6]) reduction(max:b[2:])`.
- State carriers in the test body: arrays/buffers `z`, `w`, `a`, `b`, `x`, `y`, `a2`, `y2`; top-level state `char z[10] = { 0 };`.
- Compiler builtins participate in the oracle: `__builtin_abort`, `__builtin_memcmp`.

## Control Flow
- Top-level function definitions in source order: `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- OpenMP execution path: `#pragma omp parallel for reduction(+:x[-1:p1 + 1][:p2], z[t + 2:p3]) reduction(*:y[-s:p4]) reduction(|:a[s + 3:p5]) reduction(&:w[s + 1:p6 - 1][t:p6]) reduction(max:b[2:])`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: combined parallel loop lowering and synchronization; team creation, data-sharing clauses, and barrier behavior; reduction privatization and final combination rules; worksharing loop scheduling and iteration coverage.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel for reduction(+:x[-1:p1 + 1][:p2], z[t + 2:p3]) reduction(*:y[-s:p4]) reduction(|:a[s + 3:p5]) reduction(&:w[s + 1:p6 - 1][t:p6]) reduction(max:b[2:])`.
