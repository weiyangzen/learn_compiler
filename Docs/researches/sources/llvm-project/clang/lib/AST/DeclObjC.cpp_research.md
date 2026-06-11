# Research: sources/llvm-project/clang/lib/AST/DeclObjC.cpp

Source group: `group-004829-80c9a0577506`
Grouped report: `Docs/researches/groups/group-004829-80c9a0577506_research.md`

## `sources/llvm-project/clang/lib/AST/DeclObjC.cpp`
- Purpose: core implementation of Clang’s Objective-C AST declaration nodes: containers, interfaces, protocols, categories, implementations, methods, ivars, properties, type parameters, and alias/property-impl nodes.
- Important symbols: `ObjCContainerDecl` lookup helpers (`getIvarDecl`, `getMethod`, `FindPropertyDeclaration`, `HasUserDeclaredSetterMethod`); `ObjCInterfaceDecl` definition-state and hierarchy queries (`getSuperClass`, `lookupMethod`, `lookupPrivateMethod`, `all_declared_ivar_begin`, designated-initializer logic, `getODRHash`); `ObjCMethodDecl` redeclaration/canonicalization, method-family inference, implicit `self/_cmd` creation, override/property-accessor resolution; many `Create` / `CreateDeserialized` factory functions for AST allocation/serialization.
- Dependencies/configuration: heavily uses `ASTContext` arena allocation and identifier tables, `ExternalASTSource` completion via `LoadExternalDefinition`, `ASTMutationListener` for category attachment, `ODRHash`, `LangOptions` for ARC/direct-method behavior, and protocol compatibility checks from `ASTContext`.
- Integration role: provides the semantic lookup rules that ObjC Sema and later AST consumers rely on, including precedence across class extensions, visible categories, protocols, implementations, and superclasses; also preserves serialization/redeclaration invariants.
- Risks: many lookups are recursive and linear across categories/protocols/superclasses; behavior depends on visibility and “complete definition” state; ivar-list caching must be invalidated when new ivars appear; several `FIXME` comments show callers can still hit incomplete-definition paths.
- Study notes: the highest-value paths are property lookup precedence, designated initializer inheritance, `ObjCMethodDecl::getMethodFamily`, and redeclaration/override walking, because they encode most ObjC-specific semantic policy in this file.
