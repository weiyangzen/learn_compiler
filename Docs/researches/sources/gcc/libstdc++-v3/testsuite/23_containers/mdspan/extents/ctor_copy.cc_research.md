# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/extents/ctor_copy.cc

## Purpose
Checks copy construction and converting construction between `extents` specializations.

## Important APIs/Data Structures
Focuses on rank compatibility, static-vs-dynamic extent matching, noexcept constructibility, and implicit convertibility across signed and unsigned index types.

## Control Flow
A front-loaded trait matrix rejects invalid combinations and marks valid ones as constructible or convertible, then `test_all` builds representative shapes and verifies equality after conversion.

## Dependencies
System/library headers: <mdspan>, <testsuite_hooks.h>.

## Integration Points
Later mapping and `mdspan` conversion tests depend on these extents conversions behaving correctly, so this file isolates that logic before higher-level failures become noisy.

## Risks
Runtime examples are representative rather than exhaustive; most breadth comes from the trait matrix rather than large value-space exploration.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++23 } }
