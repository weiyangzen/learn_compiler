# Research: sources/gcc/libstdc++-v3/testsuite/20_util/synchronized_pool_resource/options.cc

## Purpose
Checks the `options()` accessor and option normalization behavior for `std::pmr::synchronized_pool_resource`.

## Important APIs/data structures
- `std::pmr::synchronized_pool_resource`.
- `std::pmr::pool_options`.
- Local helper `eq` comparing `max_blocks_per_chunk` and `largest_required_pool_block`.

## Control flow
- `test01()` default-constructs a pool resource and asserts its reported options are non-zero.
- It constructs a second resource from those options and verifies the accessor round-trips them unchanged.
- It constructs a third resource from `{0, 0}` and verifies the implementation normalizes that input to the same effective options as the defaults.
- `main()` runs `test01()`.

## Dependencies
- Public header: `<memory_resource>`.
- Testsuite header: `testsuite_hooks.h`.
- Thread support configuration for synchronized pool tests.

## Integration points
- Covers an accessor path used by allocation and release tests that query `largest_required_pool_block`.
- Validates normalization semantics that other tests rely on implicitly.

## Risks
- The test expects default options to be non-zero and `{0,0}` to normalize to those same defaults; if the standard permits broader implementation latitude, this is effectively a libstdc++ behavior lock-in.
- Only two fields are compared, matching the current `pool_options` layout.

## Test/build signals
- `// { dg-do run { target c++17 } }`.
- Runtime `VERIFY` failures reveal accessor or normalization regressions in PMR pool configuration.
