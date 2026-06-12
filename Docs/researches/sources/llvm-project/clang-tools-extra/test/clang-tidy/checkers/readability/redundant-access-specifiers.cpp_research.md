# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-access-specifiers.cpp

## Purpose
Default coverage for `readability-redundant-access-specifiers`, detecting repeated access labels that do not change member access.

## Important APIs/Data Structures
Defines classes and structs with public/protected/private sections, nested records, and macro-related cases. The data model is consecutive access declarations inside C++ records.

## Control Flow
Positive fixtures place redundant access specifiers after an equivalent active access level. Negative fixtures cover valid changes, nested scopes, and macro-sensitive locations.

## Dependencies
Depends on C++ record parsing and fix-it removal of access label source ranges.

## Integration Points
Primary regression test for the check's class-scope state tracking and source rewrite behavior.

## Risks
Removing the wrong access label can change member visibility. Nested records and macros require correct scope boundaries.

## Test/Build Signals
Passing requires the default clang-tidy test run to emit expected redundant-access diagnostics and fixes.
