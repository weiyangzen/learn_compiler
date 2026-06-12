# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-string-cstr-msvc.cpp

## Purpose
MSVC-oriented test for `readability-redundant-string-cstr`, using locally modeled string-like behavior to avoid dependence on a particular standard library layout.

## Important APIs/Data Structures
Defines string-like objects with `c_str` and `data` accessors and contexts where the string object can be used directly.

## Control Flow
Positive cases expect warnings and fixes removing redundant accessor calls. The fixture verifies both `c_str()` and `data()` diagnostic wording.

## Dependencies
Depends on clang semantic analysis of local string-like declarations and source rewrite behavior.

## Integration Points
Complements the standard `<string>` test with implementation-compatibility coverage.

## Risks
Standard library implementation differences can hide the intended type relationships. This file reduces that risk for MSVC-like environments.

## Test/Build Signals
Passing requires 4 warnings and 6 fix checks.
