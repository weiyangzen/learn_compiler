# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.visit.member/robust_against_adl.pass.cpp

## Purpose
Tests that C++26 member `variant::visit` is robust against argument-dependent lookup and incomplete-type contexts.

## Important APIs/Data Structures
Uses `std::variant<Holder<Incomplete>*, int>`, incomplete forward declaration `Incomplete`, and `Holder<T>` containing `T`. Calls both deduced-return and explicit-return member `visit` overloads.

## Control Flow
`test(bool do_it)` conditionally constructs a variant holding `nullptr`, then calls `v.visit(...)`, `v.visit<void>(...)`, and `v.visit<void*>(...)`. `main` runs it at runtime and in `static_assert`.

## Dependencies
Depends on `<variant>` and `test_macros.h`.

## Integration Points
Gated to C++26 and later via `UNSUPPORTED` lines for earlier standards. It protects the member-visit implementation from accidental ADL or instantiation of incomplete contained types.

## Risks
Template instantiation order and ADL shielding are subtle; a refactor that reaches into `Holder<Incomplete>` too eagerly can break this test.

## Test/Build Signals
Unsupported through C++23. Passing means the source compiles, runs, and is constexpr-evaluable under the C++26 test mode.
