# Research: sources/llvm-project/clang/test/Index/annotate-tokens-unexposed.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/annotate-tokens-unexposed.cpp`
Regression for Windows/MSVC target ensuring a synthesized `MSInheritanceAttr` on `Foo` does not cause tokens inside the class to become `UnexposedAttr`. It is a narrow cursor-kind stability test.
