# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/bit/header-2.cc

## Purpose
Header/version macro coverage that checks feature-test exposure and inclusion behavior for the
corresponding standard facility.

## Important APIs/Data Structures
Direct header dependencies declared in the file: `<version>`.

## Control Flow
The file is compile-only and relies on successful parsing/instantiation rather than a runtime
driver.

## Dependencies
Standard headers in play: `<version>`.
DejaGnu directives constrain how the test is consumed: `dg-do compile { target c++20`; `dg-add-
options no_pch`.

## Integration Points
Pins feature-test macro exposure for `__cpp_lib_bitops` so library headers and language-version
gating stay synchronized.

## Risks
The main regression risk is accidental broadening or narrowing of the tested overload set, which
this file catches through small but targeted inputs and compile-mode constraints.

## Test/Build Signals
Primary harness mode: compile-only checking.
Build gating and expectations: `dg-do compile { target c++20`.
