# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.wrap/func.wrap.func/derive_from.verify.cpp

## Purpose
Negative compile test confirming allocator-extended `std::function` constructors are unavailable in C++17 and later.

## Important APIs/Data Structures
`S` derives from `std::function<void()>`; the invalid construction uses `std::allocator_arg`, `std::allocator<int>`, and an existing `S`.

## Control Flow
Function `f` constructs a valid `S` from a lambda, then attempts allocator construction and expects a no-matching-constructor diagnostic.

## Dependencies
Direct includes are `<functional>`, `<memory>`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This enforces the P0302R1 removal of allocator support from `std::function` constructors in modern standard modes.

## Risks
Leaving removed constructors enabled can expose obsolete API and conflict with the standard; removing too much would break valid inherited construction.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14`. This is a negative compile test using `expected-error` comments; success means the compiler rejects the marked constructs with the expected diagnostics.
