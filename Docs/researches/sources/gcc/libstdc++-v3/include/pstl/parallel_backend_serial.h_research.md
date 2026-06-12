# Research: sources/gcc/libstdc++-v3/include/pstl/parallel_backend_serial.h

## Purpose
This header provides the serial backend implementation of the PSTL parallel-backend interface. It preserves the same backend API shape as TBB or OpenMP, but executes work inline and sequentially.

## Important APIs/data structures
- `__buffer` for temporary raw storage using `std::allocator`.
- Backend entry points: `__parallel_for`, `__parallel_reduce`, `__parallel_transform_reduce`, `__parallel_strict_scan`, `__parallel_transform_scan`, `__parallel_stable_sort`, `__parallel_merge`, and `__parallel_invoke`.
- `__cancel_execution()` is present as a no-op compatibility hook.

## Control flow
- All operations execute directly in the calling thread.
- Range-based routines call the supplied body once on the entire range or delegate directly to supplied leaf operations.
- Scan helpers compute a full reduction first, call the apex hook, then run the scan hook over the entire range.

## Dependencies
- Includes standard `<algorithm>`, `<cstddef>`, `<memory>`, `<numeric>`, and `<utility>`.
- Uses backend tags from `__pstl::__internal`, but defines no tag types itself.
- Relies on caller-supplied lambdas/functors for all substantive work.

## Integration points
- Satisfies the same `__par_backend` contract consumed by `parallel_impl.h` and `numeric_impl.h`.
- Useful as a correctness baseline when policy dispatch selects parallel structure but build configuration disables real parallelism.
- The `__buffer` type mirrors the TBB backend’s scratch-storage abstraction, keeping higher-level algorithms backend-agnostic.

## Risks
- Because it preserves the parallel backend API, callers may assume cancellation or chunked scheduling semantics that do not exist here.
- The allocator-backed `__buffer` does not defend against allocation failure locally.
- Inline sequential execution can mask race or ordering bugs that only appear under the TBB backend.

## Test/build signals
- This header is the simplest backend and therefore a likely baseline for compile and semantic tests.
- The one-shot whole-range behavior is a useful reference for validating higher-level PSTL algorithms independent of scheduler effects.
- Since every backend entry point is present, successful inclusion is a strong interface-completeness signal.
