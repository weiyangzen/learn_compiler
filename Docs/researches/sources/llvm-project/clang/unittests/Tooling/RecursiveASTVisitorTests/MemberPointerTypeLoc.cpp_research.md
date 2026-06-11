# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/MemberPointerTypeLoc.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/MemberPointerTypeLoc.cpp`
Purpose: tests `TypeLoc` traversal inside member-pointer types and a null-`ClassTInfo` crash case. Key symbols: `MemberPointerTypeLocVisitor`, `VisitTemplateTypeParmTypeLoc`, `VisitRecordTypeLoc`. Deps: `TestVisitor.h`. Role: ensures class/type components of `void(Bar::*Foo)(int)`-style syntax are reachable and that malformed input fails cleanly rather than crashing. Risks/study notes: second test is specifically defensive robustness coverage.
