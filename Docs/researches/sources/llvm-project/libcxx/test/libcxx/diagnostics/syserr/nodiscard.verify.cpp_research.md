# Research: sources/llvm-project/libcxx/test/libcxx/diagnostics/syserr/nodiscard.verify.cpp

## Purpose
Verifies nodiscard annotations in `<system_error>` types by intentionally ignoring observer results that should warn.

## Important APIs/Data Structures
Important APIs/data structures include `std::error_code`, `std::error_condition`, `std::domain_error`, `std::errc`, `std::error_category`, `std::generic_category`, `std::invalid_argument`, `std::length_error`, `std::logic_error`, `std::make_error_code`, `std::make_error_condition`, `std::out_of_range`, and others. Local helper functions/classes: `test`.

## Control Flow
The file is either compile-diagnostic driven or a minimal `main` that constructs standard-library objects and validates expected behavior with assertions.

## Dependencies
Depends on `<stdexcept>`, `<system_error>`.

## Integration Points
It integrates with libc++ lit feature gating and catches platform/configuration regressions outside the main standard conformance tree.

## Risks
Risks include platform-specific availability, nodiscard wording changes, and configuration flags whose behavior depends on the lit substitution environment. Expected diagnostics include: `ignoring return value of function declared with 'nodiscard' attribute`; `ignoring return value of function declared with 'nodiscard' attribute`; `ignoring return value of function declared with 'nodiscard' attribute`; `ignoring return value of function declared with 'nodiscard' attribute`; ... .

## Test/Build Signals
This is a clang verify-style negative test; expected diagnostics in comments are the success condition.
