# Research: sources/gcc/libstdc++-v3/include/debug/helper_functions.h

## Purpose
This header provides foundational utility traits and helpers for the debug iterator subsystem. It abstracts what can be known about iterator distance, singularity, range validity, and advancement.

## Important APIs/Data Structures
The central data structure is `_Distance_precision`, whose values distinguish no information, equality-only knowledge, sign knowledge, max-size knowledge, and exact distance. `_Distance_traits` maps iterators to a `(difference, precision)` pair type. Key helper functions are `__get_distance`, `__check_singular`, `__valid_range`, `__can_advance` declarations for safe iterators, and the wrapper-stripping helpers `__base` and `__unsafe`.

## Control Flow
The header uses iterator-category dispatch to compute as much distance information as safely possible. For ordinary input iterators it can often only tell equality; for random-access iterators it can compute exact signed distance. Range validation first checks singularity, then augments that with distance information when available. Several overloads are only declared here for `_Safe_iterator` and `_Safe_local_iterator`, leaving the concrete debug-iterator behavior to other headers.

## Dependencies
Direct dependencies are `<bits/move.h>`, `<bits/stl_iterator_base_types.h>`, `<bits/stl_pair.h>`, and, for pre-C++11, `<bits/cpp_type_traits.h>`.

## Integration Points
`debug/functions.h` and `debug/macros.h` depend on these helpers to reason about iterators without directly knowing their concrete category or debug-wrapper status. The declarations for safe-iterator-specific overloads connect this header to the broader safe-iterator implementation.

## Risks
The helpers intentionally trade precision for safety, so some invalid ranges can escape early rejection when only weak iterator properties are known. Constant-evaluation branches also bypass some singularity checks because of historical compiler/library issues, which weakens debug coverage in constexpr contexts.

## Test/Build Signals
Good signals are tests that compare behavior across input, forward, and random-access iterators, plus cases involving singular safe iterators and safe local iterators. Constexpr-oriented regression tests are also relevant.
