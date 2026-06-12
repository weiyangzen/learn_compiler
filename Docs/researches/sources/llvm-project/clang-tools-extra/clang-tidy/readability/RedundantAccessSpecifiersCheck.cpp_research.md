# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantAccessSpecifiersCheck.cpp

## Purpose
Implements detection and removal of redundant `public:`, `protected:`, and `private:` labels inside C++ records.

## Important APIs/Data Structures
Uses `CXXRecordDecl`, `AccessSpecDecl`, `DeclContext::specific_decl_iterator`, `AccessSpecifier`, diagnostics, and removal fix-its. The `CheckFirstDeclaration` option is declared in the header and read during checking.

## Control Flow
`registerMatchers` finds any `cxxRecordDecl` containing an `accessSpecDecl`. `check` iterates access specifier declarations in source order. The first specifier can be diagnosed if it repeats the implicit class or struct default and `CheckFirstDeclaration` is enabled. Later specifiers are diagnosed when their access matches the previous non-macro specifier.

## Dependencies
Uses clang AST context and AST match finder. It relies on source locations from access specifier declarations.

## Integration Points
Registered as `readability-redundant-access-specifiers`. It emits notes pointing to the previous access specifier for repeated explicit labels.

## Risks
Macro-expanded access labels are skipped or reset tracking, which avoids unsafe fixes but may hide adjacent redundancies. Unions and record default accessibility must remain semantically correct.

## Test/Build Signals
Tests should cover class default private, struct default public, repeated labels, macro labels, and `CheckFirstDeclaration`.
