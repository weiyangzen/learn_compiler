# Research: sources/linux/samples/rust/rust_minimal.rs

## Purpose
Provide the smallest Rust kernel module sample with a parameter and allocation.

## Important APIs/Data Structures
Defines `RustMinimal` with a `KVec<i32>` and module parameter `test_parameter: i64`.

## Control Flow
Init logs module state and parameter value, allocates a vector, pushes three integers, and returns module state. Drop logs the vector and exit message.

## Dependencies
Requires Rust kernel support and kernel allocation through `GFP_KERNEL`.

## Integration Points
Shows `module!`, `kernel::Module`, module parameters, logging macros, and `KVec`.

## Risks
Allocation failure aborts module initialization, as expected.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_MINIMAL`; load/unload logs and parameter output validate behavior.
