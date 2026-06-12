# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.variant/variant.ctor/copy.pass.cpp

## Purpose
Tests `std::variant` copy construction, including deleted copy construction, triviality propagation, copying active alternatives, valueless copying, and constexpr behavior.

## Important APIs/Data Structures
`std::variant(variant const&)`, `std::get`, `std::in_place_index`, `std::in_place_type`, `std::is_copy_constructible`, `std::is_trivially_copy_constructible`, and local copy-model types `NonT`, `NoCopy`, `MoveOnly`, `NTCopy`, `TCopy`, `TCopyNTMove`, and `NonTrivialCopyCtor`.

## Control Flow
SFINAE and triviality checks precede basic copy tests. Exception-enabled code makes a variant valueless and verifies copy construction preserves that state. Separate constexpr suites cover C++17-trivial and C++20 non-trivial cases.

## Dependencies
Uses `<variant>`, `<type_traits>`, `<cassert>`, `test_macros.h`, and `test_workarounds.h`; exception tests are guarded.

## Integration Points
Checks libc++ special-member propagation, including P0602R4 and MSVC trait workarounds, through public type traits and runtime state.

## Risks
Compiler trait inconsistencies can affect triviality expectations. Valueless-copy behavior depends on exception paths that are unavailable in no-exception configurations.

## Test/Build Signals
C++17+ `.pass.cpp`; runtime assertions, trait static assertions, and C++20 constexpr static assertions must all hold.
