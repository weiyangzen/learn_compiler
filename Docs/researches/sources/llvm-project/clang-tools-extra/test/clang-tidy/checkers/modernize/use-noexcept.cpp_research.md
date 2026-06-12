# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-noexcept.cpp

## Purpose
This is the baseline regression test for `modernize-use-noexcept`, converting deprecated dynamic exception specifications to `noexcept` forms in C++11/C++14.

## Important APIs/Data Structures
Fixtures include free functions, templates, `throw(...)`, non-empty `throw(A, B)`, function-pointer parameters, macro-spelled `THROW`, nested function types, defaulted constructors, operator delete, destructors, member function pointers, templates, typedefs, and already-valid `noexcept` declarations.

## Control Flow
The single run uses C++11 and C++14 modes with exceptions enabled. Empty `throw()` becomes `noexcept`; non-empty or ellipsis specifications become `noexcept(false)`.

## Dependencies
It depends on Clang exception-specification parsing, macro source spelling, template declaration handling, and FileCheck.

## Integration Points
The test verifies the check's core matcher and fix-it emission across common function declarators and special members.

## Risks
Risks include invalid rewriting of nested function types, confusion between exception specifications and `throw` expressions, duplicate template diagnostics, and incorrect treatment of operator delete/destructor specifications.

## Test/Build Signals
Passing requires all expected diagnostics and exact fixes, while already-`noexcept` functions remain unchanged.
