# Research: sources/llvm-project/clang/include/clang/Basic/Attributes.h

Source group: `group-004782-d5a7f1a91298`
Grouped report: `Docs/researches/groups/group-004782-d5a7f1a91298_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Attributes.h`
- Purpose: public declarations for attribute availability queries.
- Important symbols: three `hasAttribute(...)` overloads taking either `StringRef` names or `IdentifierInfo*`, plus optional `CheckPlugins`.
- Dependencies/integration: sits above `AttributeCommonInfo::Syntax`, `TargetInfo`, and `LangOptions`; likely used by parser/sema and feature-test style queries.
- Risks/study notes: plugin participation is explicit in one overload, so attribute recognition is not purely static; this header is declaration-only, so behavior depends on unseen implementation.
