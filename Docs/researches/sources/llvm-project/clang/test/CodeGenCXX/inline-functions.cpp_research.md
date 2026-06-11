# Research: sources/llvm-project/clang/test/CodeGenCXX/inline-functions.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/inline-functions.cpp`
- Purpose: tests which inline/constexpr/friend/specialization definitions are emitted in normal Itanium mode versus MS compatibility mode.
- Important symbols/config: inline members `A::f`, `B<char>::f`, `f1`, friend-in-template/member cases, extern-inline combinations, constexpr functions, primary-template specialization cases, inline methods in `TypeWithInlineMethods`, `PR22959::Foo`.
- Dependencies/integration: Darwin vs MS-compat Windows; focuses on linkage/emission presence (`linkonce_odr`, `weak_odr`, or no emitted definition).
- Risks/study notes: dense linkage-policy coverage; useful for studying how MSVC compatibility intentionally differs from normal C++ inline emission.
