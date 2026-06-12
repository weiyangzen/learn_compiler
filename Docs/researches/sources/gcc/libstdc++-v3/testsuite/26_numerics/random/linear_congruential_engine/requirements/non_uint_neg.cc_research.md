# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/linear_congruential_engine/requirements/non_uint_neg.cc

## Purpose
- This negative compile-time test validates that invalid use of `std::linear_congruential_engine` is rejected. Its main job is to preserve required constraints and prevent accidental acceptance of unsupported template arguments or result types.

## Important APIs/Data Structures
- `std::linear_congruential_engine` is the primary type under test.

## Control Flow
- The file relies on a declaration or expression at namespace scope to trigger the expected diagnostic during compilation.

## Dependencies
- Headers: `<random>`.
- DejaGNU directives shape execution: `{ dg-do compile { target c++11 } }`; `{ dg-require-cstdint "" }`; `{ dg-error "not a valid type" "" { target { ! c++20 } } 31 }`; `{ dg-error "from 'int' to 'double'" "" { target c++20 } 31 }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `26.4.3.1 class template linear_congruential_engine [rand.eng.lcong]`; `26.4.2.2 Concept RandomNumberEngine [rand.concept.eng]`.

## Risks
- The expected failure is tied to compiler diagnostics, so wording and line-number changes can make the test brittle across language modes.
- The test is intentionally narrow: it catches one constructor, operator, or regression path, but not the entire state space of the random component.

## Test/Build Signals
- primary mode: `compile`, language target: `C++11`, expected compile diagnostic present.
- Notable build constraints: `{ dg-require-cstdint "" }`.
