# Research: sources/llvm-project/clang/test/SemaCXX/lookup-member.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lookup-member.cpp`
- `Purpose / integration`: Tests member lookup ambiguity rules, especially when static members/templates appear through multiple base subobjects.
- `Key points`: Top-level `using A::String` conflict checks name injection; `UnambiguousStaticMemberTemplate` shows identical static members are okay through multiple bases, while `UnambiguousReorderedMembers` distinguishes same declaration sets from genuinely different overload sets. Study note: static-ness suppresses some ambiguity that would exist for non-static members.
