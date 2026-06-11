# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-overloads.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-overloads.cpp`
- Purpose: confirms distinct overloads with the same source name each get their own MV family.
- Important symbols/config: `foo_overload(int)` and `foo_overload(void)` each have the four-version x86 MV set; `bar2()` calls both families.
- Dependencies/integration: overload resolution must occur before MV family grouping, and resolver/ifunc names must be signature-specific.
- Risks: protects against accidentally merging overloads into one resolver set. Good simple counterpart to the namespace-differentiation test.
