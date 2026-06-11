# Research: sources/llvm-project/clang/test/Modules/using-decl-friend.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/using-decl-friend.cpp`
- Purpose: simpler friend/using-declaration regression test across sibling submodules.
- Important symbols/configuration: module `B.X` introduces `friend class X` inside `N::Friendly`; module `B.Y` contains the actual `N::X` declaration; importing `A` and `B.X`, then `using N::X;`, must make `X *p;` valid.
- Dependencies/integration: all module contents are embedded with `#pragma clang module`.
- Risks/study notes: demonstrates that friend-based name injection and later using-declarations must cooperate even when the canonical declaration lives in a different submodule.
