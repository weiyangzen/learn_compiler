# Research: sources/llvm-project/clang/include/clang/Sema/CMakeLists.txt

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/CMakeLists.txt`
- Purpose: generates Sema-side attribute helper `.inc` files from `../Basic/Attr.td` via `clang_tablegen`.
- Important symbols/config: targets `ClangAttrTemplateInstantiate`, `ClangAttrParsedAttrKinds`, `ClangAttrIsTypeDependent`, `ClangAttrSpellingListIndex`, `ClangAttrParsedAttrImpl`.
- Dependencies/integration/risk: build-time dependency on attribute TableGen schema; changes to `Attr.td` fan out here, and missing/generated-file mismatches break attribute parsing/sema glue.
