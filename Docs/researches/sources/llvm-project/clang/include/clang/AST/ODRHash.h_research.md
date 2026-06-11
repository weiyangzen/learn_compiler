# Research: sources/llvm-project/clang/include/clang/AST/ODRHash.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/ODRHash.h`
- Purpose: declares `ODRHash`, a stable, pointer-independent hash builder for AST content used to detect ODR violations across modules/runs.
- Important symbols: specialized entry points for `CXXRecordDecl`, `RecordDecl`, `ObjCInterfaceDecl`, `FunctionDecl`, `EnumDecl`, and `ObjCProtocolDecl`; generic `AddDecl`, `AddType`, `AddStmt`, `AddTemplateArgument`, etc.; internal `DeclNameMap`, deferred `Bools`, and `FoldingSetNodeID`.
- Dependencies/configuration: depends on declaration names, types, template machinery, `NestedNameSpecifier`, statements, and APValues. Stability is achieved by hashing content and assigning map indices rather than using raw pointers.
- Integration role: structural fingerprinting for cross-module consistency checking, especially for declarations whose semantic identity must match exactly.
- Risks: hash quality depends on consistent traversal policy and coverage of all semantically relevant fields; omissions lead to false negatives, over-inclusion can lead to noisy mismatches. `isSubDeclToBeProcessed` is a crucial filter determining which nested decls participate.
- Study notes: `CalculateHash()` folds deferred booleans at the end to shrink the main ID footprint. The specialized `Add*Decl` methods are intended for ODR checking and compare more than generic `AddDecl`.
