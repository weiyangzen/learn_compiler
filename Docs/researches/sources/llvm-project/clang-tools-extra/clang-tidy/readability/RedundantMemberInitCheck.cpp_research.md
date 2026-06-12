# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantMemberInitCheck.cpp

## Purpose
Implements detection of member, base, and in-class initializers that explicitly call the same default constructor that would be used implicitly.

## Important APIs/Data Structures
Key helpers are `getFullInitRangeInclWhitespaces` and matcher `initListContainsMacro`. Options are `IgnoreBaseInCopyConstructors` and `IgnoreMacros`.

## Control Flow
`registerMatchers` builds a zero-argument constructor matcher for non-trivially default-constructible classes, optionally rejecting macro-containing init lists. It matches constructor initializers for bases and fields of the same type, plus field in-class initializers. `check` emits different diagnostics for fields, member initializers, and base initializers, optionally skipping base initialization in copy constructors, and removes the redundant initializer range.

## Dependencies
Uses AST matchers, local lexer and matcher utilities, constructor initializer APIs, source manager, and lexer token navigation.

## Integration Points
Registered as `readability-redundant-member-init`; options and language gate are declared in the header.

## Risks
Union, const-field, macro, and copy-constructor cases are deliberately constrained. Whitespace-inclusive removal recursively walks preceding `=` tokens and can affect formatting if token ranges are unexpected.

## Test/Build Signals
Tests should cover constructor member and base initializers, in-class initializers, copy constructors with the option on/off, union fields, const fields, macros, and class types with non-trivial default constructors.
