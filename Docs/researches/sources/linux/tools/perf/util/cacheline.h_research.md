# Research: sources/linux/tools/perf/util/cacheline.h

## Purpose
Declares cache line size lookup and inline helpers to compute cache-line base address and offset.

## Important APIs/data structures
- `cacheline_size()` returns detected line size.
- `cl_address(address, double_cl)` masks an address down to the cache-line base.
- `cl_offset(address, double_cl)` returns the offset inside a cache line.

## Control flow
Helpers fetch the cache line size, optionally double it for adjacent-cacheline-prefetch architectures, then apply power-of-two masks.

## Dependencies
Uses Linux compiler annotations and integer/bool types from surrounding perf includes.

## Integration points
Consumed by memory/cacheline reporting code that groups sampled addresses.

## Risks
Assumes cache line size is a power of two and nonzero. `double_cl` changes both base and offset semantics and must match architecture configuration.

## Test/build signals
Unit tests can check known addresses for a mocked or known cacheline size and both `double_cl` states.
