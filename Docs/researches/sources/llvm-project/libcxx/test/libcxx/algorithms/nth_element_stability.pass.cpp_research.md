# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/nth_element_stability.pass.cpp

## Purpose
This test validates libc++'s debug randomization of unspecified stability for `std::nth_element` when `_LIBCPP_DEBUG_RANDOMIZE_UNSPECIFIED_STABILITY` is enabled.

## Important APIs/Data Structures
It defines `MyType` values that share equivalent sort keys but retain identity fields. Helpers such as `deterministic`, `test_randomization`, `test_same`, and `test_constexpr` compare whether algorithm output order changes where stability is not specified.

## Control Flow
`main` runs runtime randomization checks, same-value safety checks, and a constexpr test. The runtime path applies `std::nth_element` to deterministic input and asserts that debug randomization perturbs otherwise stable-looking order without violating the algorithm's partition guarantee.

## Dependencies
The file includes `<algorithm>`, `<array>`, `<cassert>`, `<functional>`, `<iterator>`, `<vector>`, and `test_macros.h`. Lit excludes C++03 and adds `_LIBCPP_DEBUG_RANDOMIZE_UNSPECIFIED_STABILITY`.

## Integration Points
It targets libc++ debug randomization hooks around `nth_element`, ensuring the implementation does not accidentally promise stable ordering for equivalent elements.

## Risks
Randomization tests must avoid depending on a particular random sequence. They also need to preserve constexpr behavior where runtime randomization is unavailable.

## Test/Build Signals
Passing shows `nth_element` remains correct while debug builds expose unspecified stability through randomized ordering.
