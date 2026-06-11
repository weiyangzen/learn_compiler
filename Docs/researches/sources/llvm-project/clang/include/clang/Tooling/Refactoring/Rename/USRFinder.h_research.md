# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/USRFinder.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/USRFinder.h`
- Declares lookup helpers for mapping source locations or qualified names to `NamedDecl`s and deriving USRs from declarations.
- Important APIs are `getNamedDeclAt`, `getNamedDeclFor`, and `getUSRForDecl`.
- Integration role: foundational discovery layer for rename/refactoring tools that operate by USR.
