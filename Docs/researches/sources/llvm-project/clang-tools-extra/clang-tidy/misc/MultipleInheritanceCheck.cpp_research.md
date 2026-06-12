# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/MultipleInheritanceCheck.cpp

## Purpose
Implements a C++ check discouraging multiple implementation inheritance while allowing inheritance from pure interface classes.

## Important APIs/Data Structures
`hasBases` is a custom matcher for defined records with bases. `isInterface` recursively determines whether a base class has only interface bases, no fields, and no user-provided non-pure-virtual non-static methods. Results are memoized in `InterfaceMap`.

## Control Flow
`registerMatchers` binds defined C++ records with bases. `check` collects direct non-virtual concrete bases and virtual concrete bases, discounts virtual bases hidden by more-derived virtual or direct bases, counts remaining concrete implementation bases, and warns when more than one is present.

## Dependencies
Uses C++ AST declaration APIs, AST matchers, LLVM range algorithms, and the check header's cache.

## Integration Points
Registered as `misc-multiple-inheritance`; `onEndOfTranslationUnit` clears the interface cache.

## Risks
Interface classification depends on complete definitions and the chosen method/field criteria. Dependent or incomplete base handling is limited by AST availability.

## Test/Build Signals
Tests should cover pure interfaces, fields, concrete methods, virtual inheritance diamonds, direct plus virtual bases, and cache reuse across classes.
