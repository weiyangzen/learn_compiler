# Research: sources/gcc/libstdc++-v3/testsuite/20_util/to_address/debug.cc

## Purpose
Checks that `std::to_address` works with debug-mode iterators from `__gnu_debug::vector`.

## Important APIs/data structures
- `__gnu_debug::vector<int>`.
- Iterator returned by `v.end()`.
- `std::to_address` and `vector::data()`.

## Control flow
- `test01()` constructs a debug vector with three elements.
- It obtains a pointer from `std::to_address(v.end())` and checks that it equals `v.data() + v.size()`.
- `main()` runs the test.

## Dependencies
- Public header: `<debug/vector>`.
- Testsuite header: `testsuite_hooks.h`.

## Integration points
- Extends `to_address` coverage beyond raw and custom pointer-like types to libstdc++ debug iterators.
- Relevant to debug-mode compatibility, where iterator wrappers often differ significantly from release iterators.

## Risks
- The test assumes the debug iterator’s end position can be converted to a one-past-the-end raw pointer, which is valid here but narrower than full iterator validity checks.
- Only `end()` is tested, not begin or arbitrary positions.

## Test/build signals
- `// { dg-do run { target c++20 } }`.
- Runtime `VERIFY` failure would indicate a bug in debug iterator `to_address` support.
