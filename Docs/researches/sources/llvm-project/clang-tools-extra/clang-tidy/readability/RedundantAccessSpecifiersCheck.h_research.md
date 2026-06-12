# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantAccessSpecifiersCheck.h

## Purpose
Declares a C++ readability check that flags redundant access specifiers in classes, structs, and unions.

## Important APIs/Data Structures
`RedundantAccessSpecifiersCheck` derives from `ClangTidyCheck`, supports C++ only, and overrides `registerMatchers` and `check`. The only private option is `CheckFirstDeclaration`, defaulting to false.

## Control Flow
The constructor reads `CheckFirstDeclaration`. The implementation registers record matchers and uses the option to decide whether the first explicit access specifier should be compared to implicit record defaults.

## Dependencies
Includes `../ClangTidyCheck.h` and relies on clang AST matcher declarations through the overridden signatures.

## Integration Points
Registered by the readability module as `readability-redundant-access-specifiers`.

## Risks
The header does not override `storeOptions`, so the option is consumed but not explicitly serialized here. Any future option changes need constructor and documentation updates.

## Test/Build Signals
Build checks the class signature. Behavioral tests should validate the C++ language gate and option default.
