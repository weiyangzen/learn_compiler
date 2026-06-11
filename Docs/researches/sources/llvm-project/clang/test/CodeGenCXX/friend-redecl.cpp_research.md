# Research: sources/llvm-project/clang/test/CodeGenCXX/friend-redecl.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/friend-redecl.cpp`
- Purpose: regression for friend function definition/redeclaration interactions (`PR8864`).
- Important symbols/config: `Foo` defines inline friend `TryFoo(Foo*)` forwarding to `TryFoo(int, Foo*)`, plus friend declaration of the latter; `main` exercises lookup.
- Dependencies/integration: i386 Linux IR; ensures Clang emits the friend wrapper and resolves the redeclared overload correctly.
- Risks/study notes: sensitive to friend injection and overload lookup rules; regression would be semantic or duplicate/missing symbol emission.
