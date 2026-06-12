# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/openmp/exception-escape.cpp

## Purpose
This file tests `openmp-exception-escape`, which warns when exceptions thrown inside OpenMP structured regions are not caught within the same region.

## Important APIs/Data Structures
The file defines `thrower`, ignored exception classes `ignored` and `ignored2`, a mock `std::bad_alloc`, and functions containing `#pragma omp parallel`, `#pragma omp for`, and `#pragma omp taskwait`.

## Control Flow
The tests cover uncaught throws in parallel regions, configured ignored exception types, standalone directives that do not create a structured block, catches inside the OpenMP region, loop-header expressions, uncaught loop bodies, nested parallel/for regions, and outer catches that do or do not satisfy same-region requirements.

## Dependencies
The RUN line invokes `%check_clang_tidy` with `openmp-exception-escape`, `-fopenmp=libomp`, `-fexceptions`, and `IgnoredExceptions: 'ignored, ignored2'`.

## Integration Points
It integrates with OpenMP directive AST nodes, exception-flow analysis, ignored exception configuration, and nested structured-region attribution.

## Risks
The risky cases are nested OpenMP regions and try/catch placement. An exception caught outside an inner `for` region can still escape that region, so diagnostics must attach to the correct directive.

## Test/Build Signals
`CHECK-MESSAGES` expect warnings for uncaught `thrower()` calls in `parallel` and `for` regions, including separate diagnostics for nested regions. Ignored exception classes and `std::bad_alloc` produce no warnings.
