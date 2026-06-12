# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.void/swap/member.swap.pass.cpp

## Purpose
This test validates `std::expected<void, E>::swap(expected&)`. It mirrors free-swap behavior while directly checking the member function's constraints, `noexcept` specification, state transitions, tail-padding safety, and exception safety.

## Important APIs/Data Structures
The key API is `x.swap(y)` for `std::expected<void, E>`. The file defines `HasMemberSwap` and `MemberSwapNoexcept` concepts, local constraint-probe types, and uses shared helper types such as `ADLSwap`, `Traced`, `ThrowOnMove`, `TailClobbererNonTrivialMove`, and `CheckForInvalidWrites`.

## Control Flow
Compile-time checks verify that member swap exists only for swappable, move-constructible errors and is `noexcept` only for nothrow move construction plus nothrow swap. Runtime and constexpr checks cover valued-valued, unexpected-unexpected, valued-unexpected, and unexpected-valued swaps. Additional cases verify no invalid writes into adjacent/tail-padding storage, and exception tests verify rollback behavior when moving the error throws.

## Dependencies
The file depends on `<expected>`, `<type_traits>`, `<utility>`, `<cassert>`, `../../types.h`, and `test_macros.h`. It is limited to C++23 and newer.

## Integration Points
It exercises the member half of the `expected<void, E>` swap contract and uses the common `expected/types.h` layout probes. The `CheckForInvalidWrites` checks are specifically tied to libc++ storage layout optimizations.

## Risks
Member swap can regress independently of the free overload if implementation code paths diverge. Padding-sensitive tests are particularly important for optimized layouts using `[[no_unique_address]]` or overlapping discriminator storage.

## Test/Build Signals
Success requires concept/static assertion satisfaction, runtime assertions, `static_assert(test())`, and exception-path invariants under exception-enabled builds. A failure in `CheckForInvalidWrites::check()` indicates memory clobbering outside the active expected subobject.
