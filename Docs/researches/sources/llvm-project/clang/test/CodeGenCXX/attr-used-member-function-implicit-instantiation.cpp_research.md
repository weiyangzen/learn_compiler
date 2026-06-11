# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-used-member-function-implicit-instantiation.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-used-member-function-implicit-instantiation.cpp`
- Purpose: regression test that `__attribute__((used))` on a templated member function forces emission on implicit class template instantiation.
- Important symbols/config: `InstantiateUsedMemberDefinition::S<T>::f()` should be emitted for `S<int>` even though the function is not otherwise called.
- Dependencies/integration: template instantiation plus used-attribute emission policy.
- Risks: narrow but important; without it, `used` on templated members could be silently ignored. Good minimal reference for PR17480 behavior.
