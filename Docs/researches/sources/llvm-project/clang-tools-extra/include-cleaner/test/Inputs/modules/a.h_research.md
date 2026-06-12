# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/Inputs/modules/a.h

## Purpose
Provides a tiny module test header declaring class `A`.

## Important APIs/data structures
Uses `#pragma once` and `class A {};`.

## Control flow
No runtime control flow; it is a module/include fixture.

## Dependencies
Has no source dependencies, but is consumed under module-related compiler flags.

## Integration points
Used by `module.cpp` to verify include-cleaner behavior on module-layering-violation but compilable code.

## Risks
Changing the class or file name can break module map/header resolution assumptions in the test environment.

## Test/build signals
`module.cpp` checks that the include can be removed/edited as expected under module flags.
