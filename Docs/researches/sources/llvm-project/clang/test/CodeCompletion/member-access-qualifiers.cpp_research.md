# Research: sources/llvm-project/clang/test/CodeCompletion/member-access-qualifiers.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/member-access-qualifiers.cpp`
Checks member completion when a derived class hides a base member with cv-qualified overload differences. `deque::size() const` should be the visible preferred result, while inaccessible base `deque_base::size()` still appears marked `Hidden,InBase,Inaccessible`.
