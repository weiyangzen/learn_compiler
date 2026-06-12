# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-noexcept-macro.cpp

## Purpose
This test validates `modernize-use-noexcept` with a configured replacement macro `NOEXCEPT`.

## Important APIs/Data Structures
It defines `NOEXCEPT` differently depending on language mode, classes `A` and `B`, free functions with dynamic exception specifications, and struct `Z` with delete operators and a destructor.

## Control Flow
The check runs for C++11 and C++14 with `ReplacementString: 'NOEXCEPT'` and exceptions enabled. Empty `throw()` specifications should become `NOEXCEPT`, while non-empty dynamic specifications are removed or left as configured by safety rules.

## Dependencies
It depends on exception-specification parsing, macro replacement visibility, and FileCheck suffix handling across standards.

## Integration Points
This file exercises option-driven replacement in function declarations, operator delete declarations, and destructors.

## Risks
The check must not replace throwing dynamic specifications with an incorrect non-throwing macro. It also must handle macro definitions that vary by standard mode.

## Test/Build Signals
Passing requires expected warnings for `throw()` and `throw(T)` cases, fixes using `NOEXCEPT` where appropriate, and preservation/removal behavior for unsafe dynamic specifications.
