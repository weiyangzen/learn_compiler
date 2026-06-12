# Research: sources/llvm-project/libcxx/include/__pstl/cpu_algos/cpu_traits.h

## Purpose
Declares the CPU backend traits contract used by shared PSTL CPU algorithm templates. It documents the minimal basis a CPU backend must provide.

## Important APIs/Data Structures
The central declaration is `template <class _Backend> struct __cpu_traits;`. Required static operations documented in the file are `__for_each`, `__transform_reduce`, `__merge`, `__stable_sort`, `__cancel_execution`, and `__lane_size`.

## Control Flow
This file has no runtime control flow. It supplies the compile-time extension point that CPU algorithm templates call for chunking, reductions, sorting, merging, cancellation, and SIMD lane sizing.

## Dependencies
Depends only on `__config`, macro hygiene, and C++17 mode.

## Integration Points
Concrete backends specialize `__cpu_traits` in backend headers such as `libdispatch.h` and `std_thread.h`. CPU algorithm headers call these traits to remain backend-agnostic.

## Risks
The contract is comment-documented rather than enforced by concepts. Missing or incompatible trait members fail later during template instantiation, which can make diagnostics indirect.

## Test/Build Signals
Compile-only tests should instantiate every CPU algorithm template against each backend traits specialization. Negative tests can verify useful diagnostics for incomplete traits.
