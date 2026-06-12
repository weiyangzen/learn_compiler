# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.visit/robust_against_adl.pass.cpp

## Purpose
Tests that non-member `std::visit` is robust against ADL and incomplete-type instantiation.

## Important APIs/Data Structures
Uses `std::variant<Holder<Incomplete>*, int>`, an incomplete type, and visitors returning `void`, deduced pointer, explicit `void`, and explicit `void*`.

## Control Flow
`test(bool do_it)` conditionally constructs a variant and calls `std::visit` overloads. `main` runs the test, with C++20-and-later static assertion for explicit-return overloads.

## Dependencies
Depends on `<variant>` and `test_macros.h`.

## Integration Points
Protects `std::visit` implementation from ADL hazards and eager instantiation. Explicit-return overload checks are only compiled when `TEST_STD_VER > 17`.

## Risks
Incomplete types can break if visit implementation tries to form operations on `Holder<Incomplete>` instead of only visiting the pointer alternative.

## Test/Build Signals
Unsupported before C++17. Passing means compilation and runtime success; C++20+ additionally requires constexpr success.
