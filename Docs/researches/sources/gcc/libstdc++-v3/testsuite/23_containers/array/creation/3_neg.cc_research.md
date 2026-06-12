# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/array/creation/3_neg.cc

## Purpose
This file is a negative regression test for `std::array`. It intentionally exercises invalid construction, access, or modifier usage and expects the library/compiler to reject it or trip debug assertions instead of silently accepting the misuse. The testsuite mode is negative test, compile-only.

## Important APIs/Data Structures
- Key APIs exercised: `std::to_array`, `at`, `put`.
- Named local types/aliases involved: `X`, `MoveOnly`.

## Control Flow
The main logical work happens inside `test01, test02, test03`. Success is determined by directive-based expected diagnostics.

## Dependencies
Headers used: `<array>`. DejaGnu directives present: `dg-options "-Wno-unused-result" `, `dg-do compile { target c++20 `, `dg-error "here" `, `dg-error "here" `, `dg-error "here" `, `dg-error "here" `, `dg-prune-output "static assertion failed" `, `dg-prune-output "use of deleted function" `, ... .

## Integration Points
Primary library touchpoints are `std::to_array`, `at`, `put`. The case connects `std::array` to adjacent standard components such as tuple protocols, range access, comparison operators, or constexpr evaluation depending on the subdirectory. Language-mode gating ties the file to `c++20` behavior, so the test doubles as an integration check between headers and the active standard dialect.

## Risks
Negative tests are brittle against diagnostic wording changes, so they can fail during harmless compiler message refactors.

## Test/Build Signals
- Harness directives: `dg-options "-Wno-unused-result" `; `dg-do compile { target c++20 `; `dg-error "here" `; `dg-error "here" `; `dg-error "here" `; `dg-error "here" `; `dg-prune-output "static assertion failed" `; `dg-prune-output "use of deleted function" `; `dg-prune-output "could not convert" `
- Execution model: negative test, compile-only.
- Defined entry/test functions: `test01()`, `test02()`, `test03()`.
- Primary success signal: expected-diagnostic annotations.
- Most visible exercised APIs: `std::to_array`, `at`, `put`.
