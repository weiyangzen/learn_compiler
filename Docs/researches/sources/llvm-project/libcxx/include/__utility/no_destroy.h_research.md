# Research: sources/llvm-project/libcxx/include/__utility/no_destroy.h

## Purpose
Provides storage for objects that are intentionally never destroyed.

## Important APIs/Data Structures
`__uninitialized_tag` and `__no_destroy<T>` support immediate construction, deferred `__emplace`, and access through `__get` without a destructor.

## Control Flow
The object is placement-new constructed into aligned character storage. `__get` reinterprets the storage as `T`; no destructor is called by `__no_destroy`.

## Dependencies
Uses `forward` and config alignment macros.

## Integration Points
Used for function-local or static-like internal objects where destruction order or teardown cost should be avoided.

## Risks
Skipping destruction is intentional but dangerous for resource-owning types unless process-lifetime ownership is acceptable. Double emplacement without manual lifetime handling is unsafe.

## Test/Build Signals
Tests should cover construction forwarding, deferred emplacement, address stability, and no destructor invocation using instrumentation.
