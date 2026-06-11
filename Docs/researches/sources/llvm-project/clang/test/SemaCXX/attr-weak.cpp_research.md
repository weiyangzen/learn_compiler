# Research: sources/llvm-project/clang/test/SemaCXX/attr-weak.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-weak.cpp`
Purpose: cover `weak` on variables/functions/classes, internal-linkage rejection, namespace misuse, template instantiations, constexpr comparisons against weak symbols/member pointers, and `weak_import` redeclaration ordering. This is ABI/linkage-heavy coverage with a notable constant-evaluation risk around weak addresses.
