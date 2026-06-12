# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/version.cc

## Purpose
Feature-test macro check for `<mdspan>`.

## Important APIs/Data Structures
Validates `__cpp_lib_mdspan` and, in later modes, `__cpp_lib_aligned_accessor` against the expected standard values.

## Control Flow
The translation unit is purely preprocessor-driven: it includes `<mdspan>` and emits `#error` when a required macro is missing or has the wrong value for the active language mode.

## Dependencies
System/library headers: <mdspan>.

## Integration Points
This guards the public feature-signaling layer that downstream code and tests use to decide whether to enable mdspan features.

## Risks
Macro-value tests are inherently tied to evolving WG21 values, so they need maintenance whenever the standard macro contracts change.

## Test/Build Signals
Primary dg directives: { dg-do preprocess { target c++23 } }; { dg-add-options no_pch }
