# Research: sources/llvm-project/flang-rt/unittests/Runtime/tools.h

## Purpose
This header provides shared test helpers for Flang runtime unit tests, primarily a descriptor-backed array factory used throughout the runtime test suite.

## Important APIs/data structures
`StoreElement(void *, const A &, std::size_t)` copies scalar values into descriptor storage. A string overload copies fixed-length character data with an assertion that the destination length fits. `MakeArray<CAT, KIND, A>` creates an allocatable `Descriptor`, sets one-based bounds from a shape vector, allocates storage, and stores each data element.

## Control flow
`MakeArray` derives rank from `shape.size()`, creates a descriptor with `Descriptor::Create`, sets bounds for each dimension, allocates with `Allocate(kNoAsyncObject)`, checks allocation status, and sequentially writes source data into the element buffer.

## Dependencies
Dependencies include gtest, runtime descriptor and type-code headers, allocation helpers, C++ type helpers, `<cstdint>`, `<cstring>`, and `<vector>`.

## Integration points
Most descriptor-based unit tests in this group use `MakeArray` to build inputs. The helper standardizes one-based array bounds, descriptor allocation attributes, element length defaults, and raw data initialization.

## Risks
Because it is a test helper, a bug here can mask or create failures across many unrelated runtime tests. Character element-length assertions and complex default element length are especially important for correct descriptor storage.

## Test/build signals
There are no direct tests in this header, but successful compilation and passing dependent runtime tests validate the helper. Failures in many descriptor-based tests may trace back to this shared factory.
