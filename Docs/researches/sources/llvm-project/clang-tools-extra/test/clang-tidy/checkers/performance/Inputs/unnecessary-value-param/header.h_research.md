# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/Inputs/unnecessary-value-param/header.h

## Purpose
This header is an input fixture for `performance-unnecessary-value-param`, documenting expected fix-its for expensive parameters passed by value in declarations.

## Important APIs/Data Structures
It defines `struct ABC` with a copy constructor, making it expensive to copy, and a const member function. Declarations include `f1(int, ABC, ABC)`, an overload `f1(int, ABC)`, and `f2(int, ABC)`.

## Control Flow
There is no runtime control flow. The important behavior is textual fix-it expectation: selected `ABC` parameters in declarations should become `const ABC&` while layout and comments are preserved.

## Dependencies
The header is standalone. It is intended to be included by an associated clang-tidy test that runs `performance-unnecessary-value-param`.

## Integration Points
It integrates with header-edit fix-it generation and with `header-fixed.h`, which represents expected post-fix content.

## Risks
Header fix-its are sensitive to whitespace, overload consistency, and declaration/definition matching. Incorrectly changing an overload or missing a declaration can create API mismatches.

## Test/Build Signals
`CHECK-FIXES` comments specify exact fixed declarations for the multi-parameter `f1` and `f2`; the single-parameter `f1` line has no check comment and serves as an unchanged or separately controlled case.
