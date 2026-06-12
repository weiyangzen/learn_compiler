# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/SpecialMembersTests.cpp

## Purpose
Tests `SpecialMembers`, which inserts declarations for constructors, assignment operators, and destructor special members.

## Important APIs/data structures
Uses `TWEAK_TEST(SpecialMembers)`, availability macros, `apply`, and expected generated class member declarations.

## Control flow
The test checks availability on valid structs and unavailability inside class bodies, unions, or already-complete special member sets. It then compares generated special member text for simple and reference-field structs.

## Dependencies
Depends on clang C++ record semantics, clangd tweak infrastructure, and gtest.

## Integration points
Exercises selection on record declarations and edit insertion into class bodies through `TweakTest`.

## Risks
Rules for defaulted/deleted special members, field-dependent constructors, and output ordering can change with C++ semantics or tweak implementation changes.

## Test/build signals
Pass/fail signals whether the tweak gates correctly and generates the expected special member block.
