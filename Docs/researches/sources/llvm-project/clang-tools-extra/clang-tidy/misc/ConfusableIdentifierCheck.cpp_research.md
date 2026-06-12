# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableIdentifierCheck.cpp

## Purpose
Implements detection of visually confusable Unicode identifiers that conflict within reachable declaration contexts.

## Important APIs/Data Structures
Important structures are the generated `ConfusableEntries` table from `Confusables.inc`, `skeleton`, local `Entry`, `DeclsWithinContextMap`, `NameToDecls`, and helpers `addToContext`, `addToEnclosingContexts`, and `addDeclToCheck`.

## Control Flow
During matcher callbacks, the check records named declarations except parameter-like declarations, then explicitly associates template parameters and function parameters with their owning template/function. At end of translation unit it computes a Unicode confusable skeleton for each identifier, groups identifiers by skeleton, builds transitive enclosing-context maps including canonical namespaces and base classes, then diagnoses declarations with different identifiers but the same skeleton that can conflict. It suppresses same-identifier cases, later same-context ordering duplicates, and private base-member shadow cases.

## Dependencies
Depends on Clang AST matchers and declaration APIs, preprocessor include of generated Unicode data, LLVM UTF conversion helpers, `SmallString`, `DenseMap`, `StringMap`, and source-order comparison through `SourceManager`.

## Integration Points
Registered by the misc module as the confusable identifier check. The generated table is produced by the `ConfusableTable` host tool and CMake custom command.

## Risks
The skeleton algorithm intentionally skips NFD normalization steps from Unicode TR39, so false positives or negatives are possible. End-of-translation-unit analysis can be memory-sensitive on very large files. Diagnostics depend on context modeling for namespaces, templates, functions, and inheritance.

## Test/Build Signals
Build signal requires `Confusables.inc` generation before compilation. Tests should include Unicode confusables, non-conflicting scopes, template/function parameters, namespace canonicalization, base-class conflicts, private member suppression, and repeated declarations.
