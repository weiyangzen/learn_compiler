# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ForwardDeclarationNamespaceCheck.cpp

Purpose
- Implements `bugprone-forward-declaration-namespace`, warning when an unused forward declaration may have been written in the wrong namespace because declarations or definitions with the same name exist elsewhere.

Important APIs/data structures
- Maintains `DeclNameToDefinitions`, `DeclNameToDeclarations`, and `FriendTypes` state declared in the header.
- Uses `haveSameNamespaceOrTranslationUnit()` and `getNameOfNamespace()` helpers for namespace comparison and diagnostic text.
- Matchers bind namespace/translation-unit-scope `cxxRecordDecl` nodes and all `friendDecl` nodes.

Control flow
- `registerMatchers()` records non-implicit, non-nested, non-instantiated, non-specialization class declarations/definitions and friend declarations.
- `check()` groups record definitions and declarations by simple name, and records friend-referenced canonical types to avoid false positives.
- `onEndOfTranslationUnit()` iterates unused, unreferenced forward declarations, skips macro/invalid/friend references, compares same-name declarations in other namespaces, and then same-name definitions in other namespaces, emitting warnings and notes.

Dependencies
- Depends on ASTContext, `Decl` APIs, ASTMatchers, namespace declaration contexts, LLVM string maps, and type canonicalization.

Integration points
- Registered as `bugprone-forward-declaration-namespace`.

Risks
- Matching is by simple record name, so same-name unrelated types can create noisy candidates if reference/definition filters miss context.
- The check explicitly cannot suggest fixes, and it only emits diagnostics at end of translation unit after collecting state.
- Templates, nested classes, explicit specializations, macro locations, referenced declarations, and friend declarations are deliberately filtered or skipped.

Test/build signals
- Tests should cover matching/mismatching namespaces, duplicate declarations, definitions in other namespaces, referenced and unreferenced forward declarations, friend declarations, macros, nested classes, templates/specializations, and end-of-TU diagnostics.
