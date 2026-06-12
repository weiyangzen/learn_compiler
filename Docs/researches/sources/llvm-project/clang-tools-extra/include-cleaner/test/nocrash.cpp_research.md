# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/nocrash.cpp

## Purpose
Regression-tests that the tool does not crash on references to non-identifier symbols such as overloaded operators.

## Important APIs/data structures
Defines `std::Foo`, `std::operator==`, and a call to `std::operator==(std::Foo(), 1)`.

## Control flow
The lit `RUN` line simply invokes `clang-include-cleaner %s --`; absence of crash is success.

## Dependencies
Depends on the standalone tool and clang parsing of the test source.

## Integration points
Covers AST walking and symbol naming paths for operator declarations.

## Risks
Symbol-name helpers can assume identifier-backed declarations; this test guards a known crash class.

## Test/build signals
Tool exit without crashing is the required signal.
