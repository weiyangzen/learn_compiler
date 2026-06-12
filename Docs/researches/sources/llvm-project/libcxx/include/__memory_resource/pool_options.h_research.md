# Research: sources/llvm-project/libcxx/include/__memory_resource/pool_options.h

## Purpose

Defines `std::pmr::pool_options`, the configuration object shared by synchronized and unsynchronized pool resources.

## Important APIs/data structures

The sole data structure is `pool_options` with `size_t max_blocks_per_chunk` and `size_t largest_required_pool_block` members, both default-initialized to zero to request implementation defaults.

## Control flow

There is no behavior in this header. Pool resource constructors copy the option values and normalize zero/default semantics in their implementation.

## Dependencies

Depends only on size type and libc++ configuration/PMR availability context.

## Integration points

Used by `unsynchronized_pool_resource` and `synchronized_pool_resource` constructors and `options()` accessors to expose allocation-pool tuning.

## Risks

The structure is ABI-facing; field order and type changes would affect binary compatibility. Incorrect interpretation of zero values in resource implementations would make default pool behavior nonconforming.

## Test/build signals

Build signals include PMR pool resource constructor tests and ABI layout checks. Runtime signals include `options()` returning normalized values consistent with constructor inputs and default behavior.
