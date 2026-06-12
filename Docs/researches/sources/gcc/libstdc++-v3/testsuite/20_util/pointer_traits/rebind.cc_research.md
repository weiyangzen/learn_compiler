# Research: sources/gcc/libstdc++-v3/testsuite/20_util/pointer_traits/rebind.cc

## Purpose
This file is a compile-time conformance or regression test for `pointer_traits::rebind` alias formation. It exercises the relevant library surface entirely through type checks, `static_assert`s, feature-test macros, or overload selection, so the compiler and headers alone provide the observable result.

## Important APIs/Data Structures
The primary API is `std::pointer_traits`, including its nested typedefs, `rebind` alias, and `pointer_to` customization point. Locally declared helper types drive the edge cases: `HasRebind`, `NoRebind0`, `NoRebind1`, `NoRebind2`, `NoRebindN`, `CannotRebind`. Key headers shaping the testcase are `memory`.

## Control Flow
The file’s control flow is mostly declarative: declarations and `static_assert`s force overload resolution, trait evaluation, or macro checks during compilation. Harness control is encoded with directives such as `// { dg-do compile { target c++11 } }`.

## Dependencies
Direct header dependencies include `memory`.

## Integration Points
Pointer-traits coverage integrates custom pointer-like types with allocator machinery, iterator-adjacent code, and generic containers that depend on `pointer_traits` to recover pointee and rebound-pointer information.

## Risks
The file is guarding against subtle ABI- and semantics-level regressions where type traits still compile but value category handling, aliasing, allocator propagation, or ordering/equality rules become observably wrong.

## Test/Build Signals
The primary signal is a clean compile under the requested standard mode, with compile-time checks such as `static_assert` succeeding (`static_assert` count: 6). Relevant harness directives include `// { dg-do compile { target c++11 } }`.
