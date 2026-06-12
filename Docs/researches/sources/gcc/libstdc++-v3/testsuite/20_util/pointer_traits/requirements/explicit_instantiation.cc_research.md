# Research: sources/gcc/libstdc++-v3/testsuite/20_util/pointer_traits/requirements/explicit_instantiation.cc

## Purpose
This file is a compile-time conformance or regression test for explicit instantiation requirements for `std::pointer_traits`. It exercises the relevant library surface entirely through type checks, `static_assert`s, feature-test macros, or overload selection, so the compiler and headers alone provide the observable result.

## Important APIs/Data Structures
The primary API is `std::pointer_traits`, including its nested typedefs, `rebind` alias, and `pointer_to` customization point. Locally declared helper types drive the edge cases: `P1`, `P2`, `pointer_traits`. Key headers shaping the testcase are `memory`.

## Control Flow
The compilation unit is designed so that successful parsing, substitution, and template instantiation are themselves the pass condition. Harness control is encoded with directives such as `// { dg-do compile { target c++11 } }`.

## Dependencies
Direct header dependencies include `memory`.

## Integration Points
Pointer-traits coverage integrates custom pointer-like types with allocator machinery, iterator-adjacent code, and generic containers that depend on `pointer_traits` to recover pointee and rebound-pointer information.

## Risks
The file is guarding against subtle ABI- and semantics-level regressions where type traits still compile but value category handling, aliasing, allocator propagation, or ordering/equality rules become observably wrong.

## Test/Build Signals
The primary signal is a clean compile under the requested standard mode, with compile-time checks such as `static_assert` succeeding (`static_assert` count: 0). Relevant harness directives include `// { dg-do compile { target c++11 } }`.
