# Research: sources/llvm-project/clang/lib/Index/IndexBody.cpp

Source group: `group-004943-7bb71ce40fe0`
Grouped report: `Docs/researches/groups/group-004943-7bb71ce40fe0_research.md`

## `sources/llvm-project/clang/lib/Index/IndexBody.cpp`
- Purpose: indexes symbol references and roles inside statement/expression bodies using a `RecursiveASTVisitor`.
- Important symbols/configuration: `BodyIndexer` tracks `StmtStack` to infer parent context; `getRolesForRef()` derives `Read`, `Write`, `AddressOf`, `Call`, `Dynamic`, and relation roles from surrounding AST patterns; `addCallRole()` attaches `RelationCalledBy`; special handling exists for dependent references via `HeuristicResolver`, Objective-C messaging/property forms, constructors/destructors/operators, designated initializers, lambda captures, init-list semantic vs syntactic forms, concepts, and type constraints.
- Dependencies: `IndexingContext`, AST nodes for C++/ObjC/concepts/lambdas, `RecursiveASTVisitor`, `clang::Sema::HeuristicResolver`.
- Integration role: this is the statement-level half of indexing, complementing declaration indexing by classifying how symbols are used inside executable or dependent code.
- Risks: role inference is heuristic and parent-stack based, so subtle AST form changes can alter roles; dependent reference indexing intentionally bails if overload resolution yields anything other than one target; `TraverseInitListExpr` must manually avoid duplicate visits due to semantic/syntactic duality.
- Study notes: the file’s value is in its special cases, not the traversal boilerplate. Focus on `getRolesForRef`, ObjC dynamic dispatch handling, and the semantic/syntactic init-list split to understand Clang’s indexing fidelity.
