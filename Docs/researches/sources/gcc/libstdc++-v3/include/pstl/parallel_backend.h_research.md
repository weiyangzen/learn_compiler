# Research: sources/gcc/libstdc++-v3/include/pstl/parallel_backend.h

## Purpose
This header selects the active PSTL parallel backend at compile time. It is the thin configuration switch that aliases `__pstl::__par_backend` to the chosen implementation namespace.

## Important APIs/data structures
- Conditional inclusion of `parallel_backend_serial.h`, `parallel_backend_tbb.h`, or `parallel_backend_omp.h`.
- Namespace aliases `__par_backend = __serial_backend`, `__tbb_backend`, or `__omp_backend`.
- Fallback `_PSTL_PRAGMA_MESSAGE("Parallel backend was not specified")`.

## Control flow
- Pure preprocessor control flow based on `_PSTL_PAR_BACKEND_SERIAL`, `_PSTL_PAR_BACKEND_TBB`, and `_PSTL_PAR_BACKEND_OPENMP`.
- Exactly one backend namespace alias is expected to be established.
- If none is set, the file emits a diagnostic pragma rather than defining a usable backend alias.

## Dependencies
- Depends entirely on compile-time backend macros and the corresponding backend headers.
- Assumes `_PSTL_PRAGMA_MESSAGE` is already available through prior inclusion of configuration headers.

## Integration points
- Every PSTL parallel pattern calls into `__par_backend`, so this file controls the implementation strategy for the entire subset.
- `glue_execution_defs.h` includes it, making backend selection part of the umbrella PSTL include path.
- Internal numeric and algorithm implementations rely on the alias defined here to reach backend primitives.

## Risks
- Misconfigured backend macros can leave the library without a valid backend alias.
- The file does not itself enforce mutual exclusion between backends; conflicting macro definitions would depend on preprocessor ordering.
- OpenMP support is referenced but not included in the current source-file list, so this subset alone cannot validate that path.

## Test/build signals
- Strong compile-time configuration signal: the rest of PSTL parallel support is unusable without a valid alias from this header.
- In practice this header should be tested under at least serial and TBB configurations.
- The diagnostic-only fallback indicates that `pstl_config.h` is expected to catch missing backend configuration earlier.
