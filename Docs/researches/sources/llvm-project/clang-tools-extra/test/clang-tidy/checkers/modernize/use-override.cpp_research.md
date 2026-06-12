# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-override.cpp

## Purpose
This is the comprehensive baseline regression test for `modernize-use-override`, also run with `cppcoreguidelines-explicit-virtual-functions`.

## Important APIs/Data Structures
The file defines macros for virtual/override spelling, attribute macros, `Base`, and many derived fixture structs. It covers destructors, pure virtuals, final methods, attributes, ref-qualifiers, cv-qualifiers, exception specs, default arguments, macros, inline/out-of-line definitions, templates, and comments.

## Control Flow
The single run emits diagnostics for missing `override`, redundant `virtual`, and redundant `override` when `final` is present. `CHECK-FIXES` validates token removal and insertion in many declaration forms.

## Dependencies
It depends on Clang virtual override analysis, attribute and macro source ranges, C++ exception-spec parsing, and clang-tidy/FileCheck integration.

## Integration Points
The test exercises the check's central integration with C++ method declarations, destructors, pure-specifiers, function bodies, macro spellings, and the companion cppcoreguidelines check.

## Risks
High-risk areas include misplacing `override` relative to qualifiers, attributes, comments, `= 0`, or function bodies; removing required tokens; and warning on non-overrides.

## Test/Build Signals
Passing requires all expected warnings and exact fixes across the declaration matrix, with no diagnostics on documented negative sections.
