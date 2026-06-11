# Research: sources/llvm-project/clang/test/SemaCXX/invalid-template-base-specifier.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-template-base-specifier.cpp`
Purpose: no-crash test for dependent base-specifiers formed from invalid `decltype(Foo(T()))` expressions and aliases. Symbols/config: overloaded `Foo(int *)`, templates `Crash`, `Alias`, `Crash2`, `Base`, `Crash3`, and instantiating `test*()` functions. Dependencies/integration: combines overload resolution failure with template inheritance and alias instantiation notes. Risks/study: the three variants ensure recovery works whether the bad base comes directly, via alias, or wrapped in another template.
