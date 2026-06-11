# Research: sources/llvm-project/clang/test/PCH/cxx-friends.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-friends.h`
Purpose: friend-declaration fixture. Important symbols are `A` befriending `F`, `future_base::setter` as friend of `promise`, `Lazy::S` befriending `doNotDeserialize`, and libc++-style `std::valarray` / `begin` friend templates. Dependencies/integration: friend injection, access control, and module/PCH serialization. Risk/study note: comments record prior crashes with modules, so robustness matters here.
