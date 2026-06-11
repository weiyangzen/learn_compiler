# Research: sources/llvm-project/clang/test/Modules/using-decl-friend-2.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/using-decl-friend-2.cpp`
- Purpose: regression test for visibility of friend declarations referenced through `UsingShadowDecl` after redeclaration order changes across modules.
- Important symbols/configuration: module `A` defines `N::X`, module `B` defines `N::Friendly { friend class X; }`, module `C` imports both and does `using N::X;`; later `AlsoFriendly` adds another friend declaration before importing `C`, then `X *p;` must still work.
- Dependencies/integration: uses `#pragma clang module build/import` inline, so no external files are needed.
- Risks/study notes: comment identifies the bug source: the first declaration in the redecl chain becomes a friend declaration that is not ordinarily visible, but the using-shadow’s identifier namespace should still surface it.
