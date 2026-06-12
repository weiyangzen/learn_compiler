# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-member-init.cpp

## Purpose
Main coverage for `readability-redundant-member-init`, detecting constructor initializers that duplicate default member/base initialization.

## Important APIs/Data Structures
Defines many structs, bases, templates, default member initializers, copy constructors, destructor-sensitive types, macro initializers, and option `IgnoreBaseInCopyConstructors`.

## Control Flow
Positive constructors initialize members or bases to the same default state and expect diagnostics/fixes. Negative fixtures cover meaningful values, side effects, explicit defaults, dependency, and macro/comment edge cases.

## Dependencies
Depends on C++ constructor semantics, base/member initialization ordering, template parsing, and source rewrite of initializer-list entries.

## Integration Points
Central regression file for redundant member/base initializer removal and option behavior.

## Risks
Removing an initializer can change construction order, invoke different constructors, drop side effects, or alter copy-constructor behavior. Comma cleanup in initializer lists is also high risk.

## Test/Build Signals
Passing requires 26 expected warnings and 20 fix checks under the configured option.
