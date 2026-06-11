# Research: sources/llvm-project/clang/include/clang/Sema/Attr.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/Attr.h`
- Purpose: helper utilities for Sema attribute handling, mostly subject classification and low-friction attribute application.
- Important symbols: subject predicates (`isFuncOrMethodForAttrSubject`, `hasDeclarator`, `hasFunctionProto`, etc.), parameter/result accessors, `checkAttrMutualExclusion`, `handleSimpleAttribute`, `handleSimpleAttributeOrDiagnose`.
- Dependencies/integration/risk: depends on many AST decl/type classes and `SemaBase`; the second `checkAttrMutualExclusion` overload visibly calls `Diag(...)` instead of `S.Diag(...)`, which looks like a compile-time hazard if instantiated.
