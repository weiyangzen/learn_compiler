# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.variant/variant.assign/move.pass.cpp

## Purpose
Exercises move assignment for `std::variant`, covering move-only alternatives, deleted participation, triviality propagation, same/different alternative moves, valueless states, exception behavior, and constexpr execution.

## Important APIs/Data Structures
`std::variant::operator=(variant&&)`, `std::move`, `std::get`, `index`, `valueless_by_exception`, move-assignability traits, and local types including `MoveAssign`, `NTMoveAssign`, `TMoveAssign`, `TrivialCopyNontrivialMove`, and `NonTrivialMoveAssign`.

## Control Flow
Trait and noexcept checks run first, followed by valueless empty/non-empty cases, same-index move assignment, different-index assignment, throwing move paths, and trivial/non-trivial constexpr helpers. `main` invokes non-constexpr and constexpr suites.

## Dependencies
Uses `<variant>`, `<utility>`, `<type_traits>`, `<string>`, `<cassert>`, `test_macros.h`, and `variant_test_helpers.h`; exception blocks are disabled under `TEST_HAS_NO_EXCEPTIONS`.

## Integration Points
Confirms the variant implementation's move-assignment storage transitions and P0602R4 trivial special-member propagation in the libc++ test matrix.

## Risks
Move-state sentinel values and counters assume exactly which object is moved from. Exception-path assertions are implementation-sensitive where the standard permits multiple valid strategies.

## Test/Build Signals
C++17+ `.pass.cpp`; passing requires static trait checks, runtime assertions, exception-path assertions, and C++20 constexpr static assertions.
