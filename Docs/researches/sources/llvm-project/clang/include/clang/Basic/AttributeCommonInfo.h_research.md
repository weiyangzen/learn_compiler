# Research: sources/llvm-project/clang/include/clang/Basic/AttributeCommonInfo.h

Source group: `group-004782-d5a7f1a91298`
Grouped report: `Docs/researches/groups/group-004782-d5a7f1a91298_research.md`

## `sources/llvm-project/clang/include/clang/Basic/AttributeCommonInfo.h`
- Purpose: shared base metadata for parsed and semantic attributes; centralizes spelling, syntax form, scope, source range, and parsed-kind lookup.
- Important symbols: `AttributeCommonInfo::Syntax`, `Kind`, `Scope`, `AttrArgsInfo`, nested `Form`, `getParsedKind(...)`, `getCXX11AttrArgsInfo(...)`, normalization/correction helpers, and `doesKeywordAttributeTakeArgs`.
- Dependencies/integration: depends on `AttributeScopeInfo`, diagnostics, source locations, token kinds, and generated lists `AttrParsedAttrList.inc` and `RegularKeywordAttrInfo.inc`. It is the bridge between lexer/parser spelling and later Sema/AST attribute handling.
- Risks: multiple compact bitfields (`AttrKind:16`, `SyntaxUsed:4`, `SpellingIndex:4`) make layout/order assumptions important; comments explicitly warn TableGen depends on `Syntax` ordering. `isAlignas()` has a documented workaround, so alignas/_Alignas handling is intentionally subtle.
- Study notes: the `Form` object is the key abstraction for “how this attribute was written”; normalization and correction APIs imply later diagnostics can recover canonical names from GNU/Clang/MS scoped spellings.
