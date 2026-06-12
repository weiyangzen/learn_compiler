# Research: sources/gcc/libgrust/rustc-lib/core/benches/ops.rs

## Purpose
Small benchmark probing overhead associated with values that implement `Drop`.

## Important APIs/Data Structures
Defines `HasDtor` and one `#[bench]` function `alloc_obj_with_dtor`.

## Control Flow
Each iteration constructs and immediately drops a trivial stack value with a no-op destructor to isolate destructor-related overhead.

## Dependencies
Depends on `core::ops` imports and the unstable `test` crate.

## Integration Points
Integrates into `corebenches` as a very focused lifecycle-cost benchmark.

## Risks
The benchmark name mentions allocation, but the code only creates a stack value; interpretation should focus on destructor overhead, not heap allocation.

## Test/Build Signals
Build signals are the single bench function and simple drop implementation.
