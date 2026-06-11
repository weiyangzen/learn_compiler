# Research: sources/llvm-project/clang/test/CodeGenCXX/inline-hint.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/inline-hint.cpp`
- Purpose: verifies how `-finline-functions`, `-finline-hint-functions`, and `-fno-inline` affect `noinline`/`inlinehint` style attributes on explicit, implicit, and templated functions.
- Important symbols/config: class `B` with implicit members, explicit inline/non-inline methods, templates, `optnone` member, `constexprFunction`.
- Dependencies/integration: x86_64 Linux at `-O2`; `CHECK` maps functions to attribute sets under three compiler modes.
- Risks/study notes: attribute-policy test rather than actual inlining; good for seeing which declarations count as “hinted”.
