# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/sort_stability.pass.cpp

## Purpose
This test checks debug randomization of unspecified stability for `std::sort` under `_LIBCPP_DEBUG_RANDOMIZE_UNSPECIFIED_STABILITY`.

## Important APIs/Data Structures
It defines `EqualType` values with equal sort keys and identity fields. Helpers `deterministic`, `test_randomization`, `test_same`, and `test_constexpr` validate sortedness and order perturbation.

## Control Flow
`main` runs runtime randomization checks and constexpr checks. Runtime sorting of deterministic equivalent elements should not preserve a stable order when debug randomization is enabled, while constexpr sorting remains deterministic and correct.

## Dependencies
The test includes `<algorithm>`, `<array>`, `<cassert>`, `<functional>`, `<iterator>`, `<vector>`, and `test_macros.h`. It excludes C++03 and adds the debug randomization macro.

## Integration Points
It targets libc++ `std::sort` implementation hooks that randomize unspecified stability to expose code relying on non-guaranteed stable ordering.

## Risks
The test must not confuse intended instability with invalid sort results. Debug-only randomization should not leak into constexpr behavior.

## Test/Build Signals
Passing confirms `std::sort` remains correct and exposes unspecified stability under the requested debug configuration.
