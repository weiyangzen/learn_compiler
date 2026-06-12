# Research: sources/llvm-project/clang-tools-extra/clang-reorder-fields/ReorderFieldsAction.cpp

## Purpose
This file implements the AST consumer and rewrite logic for reordering fields in a named C/C++ record and updating affected constructors and aggregate initializers.

## Important APIs and Data Structures
Major helpers include `findDefinition`, safety checks, `getNewFieldsOrder`, `ReorderedStruct`, replacement helpers, initializer dependency analysis, field source-range extraction, constructor rewriting, and init-list rewriting. `ReorderingConsumer` drives the process in `HandleTranslationUnit`.

## Control Flow
The consumer finds a unique record definition, rejects unsafe rewrite cases, validates requested field order and flexible array placement, rewrites the record field declarations, rewrites C++ constructor initializer order, and rewrites aggregate `InitListExpr`s. Partial or designated initialization paths may insert explicit designators and stable-sort initializers according to the new order; unsupported cases clear replacements and report errors.

## Dependencies
It depends on `ReorderFieldsAction.h`, `Designator.h`, Clang AST/ASTMatchers/Lexer/Refactoring APIs, LLVM containers, sorting helpers, and error handling.

## Integration Points
The CLI creates `ReorderFieldsAction` and passes its AST consumer to a `RefactoringTool`. Replacements are stored in the shared map owned by the tool.

## Risks
The tool deliberately refuses multiple fields in one declaration, macro-generated multi-fields, preprocessor directives in the field region, incompatible access reordering, and unsupported partial init cases. Replacement errors are consumed in some helpers, so conflict reporting can be limited.

## Test/Build Signals
Tests should cover record lookup ambiguity, access specifiers, flexible arrays, constructor dependency warnings, comments/macros, designated initializers, omitted braces, C versus C++ aggregate behavior, and replacement conflict scenarios.
