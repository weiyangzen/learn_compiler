# Research: sources/llvm-project/clang/test/APINotes/swift-import-as.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/swift-import-as.cpp`
- Purpose: exhaustive AST regression test for Swift importer attributes injected or modified by APINotes on C/C++ declarations.
- Important symbols/config: many filtered AST dumps checking `SwiftAttrAttr`, `SwiftNewTypeAttr`, `SwiftVersionedAdditionAttr`, `unsafe`/`safe`, retain/release conventions, copyability and escapability markers.
- Dependencies/integration: includes `SwiftImportAs.h`; depends on APINotes module import and AST dumping.
- Risks/study notes: duplicated checks around opaque ref-counted types ensure no attribute duplication; versioned unsafe/safe replacement is an important precedence case.
