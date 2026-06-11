# Research: sources/llvm-project/clang/test/PCH/cxx-friends.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-friends.cpp`
Purpose: consumer validating friend declarations imported from PCH affect access and lazy deserialization correctly. Important symbols are `class F` accessing `A::x`, template `PR12585::future_base::setter` accessing `promise<T*>::k`, global `k`, and `Lazy::S *p;`; `-error-on-deserialized-decl doNotDeserialize` ensures an unrelated friend is not loaded. Dependencies/integration: friend access, nested friend templates, and lazy AST loading. Risk/study note: mixes correctness with deserialization-performance constraints.
