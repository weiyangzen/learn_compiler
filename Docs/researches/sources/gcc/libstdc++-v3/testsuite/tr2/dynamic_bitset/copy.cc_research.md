# Research: sources/gcc/libstdc++-v3/testsuite/tr2/dynamic_bitset/copy.cc

## Purpose
This test verifies copy construction and copy assignment for `std::tr2::dynamic_bitset`, with emphasis on preserving block count, size, and value equality.

## Important APIs/Data Structures
- `std::tr2::dynamic_bitset<>`.
- `num_blocks()`, `size()`, copy constructor, copy assignment, and `==`.
- `VERIFY` for test assertions.

## Control Flow
- `test01()` copy-constructs a 100-bit bitset and verifies both source and destination state.
- `test02()` default-constructs a target, copy-assigns into it, and repeats the same checks.
- `main()` runs both tests.

## Dependencies
- Includes `<tr2/dynamic_bitset>`.
- Includes `<testsuite_hooks.h>`.

## Integration Points
- Covers the value-semantic contract expected by other dynamic-bitset tests that duplicate or pass containers around.
- Also implicitly checks that copy operations do not mutate the source object.

## Risks
- Does not test self-assignment or copies of non-zero content.
- `num_blocks()` is implementation-shaped; if storage layout changes while semantics stay valid, the test could become stricter than necessary.

## Test/Build Signals
- `dg-do run { target c++11 }`.
- Regression is signaled by mismatched size, block count, or value after copy operations.
