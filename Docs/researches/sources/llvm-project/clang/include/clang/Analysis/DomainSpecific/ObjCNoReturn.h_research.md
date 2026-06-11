# Research: sources/llvm-project/clang/include/clang/Analysis/DomainSpecific/ObjCNoReturn.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/DomainSpecific/ObjCNoReturn.h`
- Purpose: recognizes Objective-C APIs that are effectively `noreturn` even if headers lack the attribute.
- Important symbols/configuration: `ObjCNoReturn` caches `Selector`s and `IdentifierInfo *` for `raise`/`NSException`; `isImplicitNoReturn(const ObjCMessageExpr *)` is the query surface.
- Dependencies/integration/risks/study notes: depends on `ASTContext`, `ObjCMessageExpr`, identifier/selector intern tables; integration role is control-flow termination modeling in ObjC analysis; risk is maintenance burden around hard-coded selector sets and framework naming changes.
