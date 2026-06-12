# Research: sources/llvm-project/libcxx/include/__pstl/backends/serial.h

## Purpose
Implements a partial PSTL backend that executes the computational basis serially using standard library algorithms.

## Important APIs/Data Structures
Specializes `__find_if`, `__for_each`, `__merge`, `__stable_sort`, `__transform`, `__transform_binary`, `__transform_reduce`, and `__transform_reduce_binary` for `__serial_backend_tag`. All return `optional` wrappers.

## Control Flow
Each specialization ignores the execution policy argument, moves iterator values where appropriate, forwards predicates/operations, invokes the corresponding serial `std::` algorithm, and returns either the algorithm result or `__empty`.

## Dependencies
Depends on `<__algorithm/find_if.h>`, `<__algorithm/for_each.h>`, `<__algorithm/merge.h>`, `<__algorithm/stable_sort.h>`, `<__algorithm/transform.h>`, `<__numeric/transform_reduce.h>`, `backend_fwd.h`, `optional`, and utility helpers.

## Integration Points
Selected by `_LIBCPP_PSTL_BACKEND_SERIAL` and stacked with the default backend, which derives non-basis algorithms from these serial operations.

## Risks
This backend is partial by design. Because operators are declared `noexcept`, user exceptions in predicates or operations are expected to be handled by the PSTL front-end policy, not by these functions.

## Test/Build Signals
Compile and run tests should instantiate all basis operations with sequenced, unsequenced, and parallel policies under the serial backend and compare results with ordinary standard algorithms.
