# Research: sources/llvm-project/libcxx/test/std/utilities/utility/utility.swap/swap.pass.cpp

## Purpose
This libc++ conformance test covers primary `std::swap` behavior. It validates move-based swap for scalars and user types, noexcept constraints, ADL interactions, and constexpr behavior. It belongs to the listed source slice and focuses on the public standard-library contract rather than implementation internals.

## Important APIs/Data Structures
The important public surface is `std::swap`, `operator=`. The test data is built from small local probe types and compile-time traits; local scaffolding includes local helper types `T`, `CopyOnly`, `MoveOnly`, `NoexceptMoveOnly`, `NotMoveConstructible`, `NotMoveAssignable`, `Tp`; helper functions `CopyOnly`, `MoveOnly`, `NoexceptMoveOnly`, `NotMoveConstructible`, `NotMoveAssignable`, `can_swap_test`, `can_swap`, `test_swap_constexpr`, `assert`, `i`, `j`, `static_assert`. These declarations are conformance probes, not reusable production APIs.

## Control Flow
Control flow is simple conformance-test flow: `main` runs the focused scenarios and returns zero after assertions pass. The assertions and template checks are organized as independent scenarios so a failure points at one overload family or trait requirement.

## Dependencies
Standard and test dependencies are `<cassert>`, `<memory>`, `<type_traits>`, `<utility>`, `"test_macros.h"`. Test-support headers provide macros/archetypes through `test_macros.h`. There are no lit feature gates in the file.

## Integration Points
It integrates with the `<utility>` swap tests and the algorithm/container code that relies on `std::swap` customization behavior. The file contributes one narrow signal under `sources/llvm-project/libcxx/test/std/utilities/utility/utility.swap` and should be interpreted together with neighboring pass/verify tests for the same standard subclause.

## Risks
Swap regressions often involve noexcept propagation, arrays, ADL customization, and move-only types. Because `std::swap` underpins many algorithms, accepting the wrong overload or adding extra moves has broad impact.

## Test/Build Signals
Test kind: runtime/constexpr `.pass.cpp` test. Lit gates: none. Signal strength: 9 static assertion(s) and 4 runtime/assert-macro check(s) detected; source size is 119 line(s).
