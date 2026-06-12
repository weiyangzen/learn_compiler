# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.modifiers/swap_exception.pass.cpp

## Purpose
Verifies that both free and member `swap` maintain `flat_map` invariants if swapping either the key container or mapped container throws.

## Important APIs/Data Structures
Important APIs are ADL `swap(m1, m2)`, `m1.swap(m2)`, and shared `check_invariant`. It uses `ThrowOnMoveContainer` as either the key or value container to force an exception during swap.

## Control Flow
`test_swap_exception_guarantee` builds two populated maps, invokes the supplied swap function, catches the injected `int`, and asserts both maps are still internally valid and, for libc++, cleared. `main` runs the helper once for free swap and once for member swap.

## Dependencies
Depends on `<flat_map>`, exception-enabled lit configuration, `test_macros.h`, and flat-map helper containers that throw on move.

## Integration Points
Targets the modifier exception-safety boundary shared by member and non-member swap, plus libc++'s recovery strategy for separated storage.

## Risks
Because the standard only requires invariant restoration, the libc++-specific empty-map assertions are guarded with `LIBCPP_ASSERT`; other implementations may recover differently. The test is disabled when exceptions are unavailable.

## Test/Build Signals
Lit disables C++03 through C++20 and `no-exceptions`; this is a runtime exception-safety test, not a constexpr test.
