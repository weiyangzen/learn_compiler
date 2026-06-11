# Research: sources/llvm-project/clang/test/Index/comment-to-html-xml-conversion-with-original-literals.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/comment-to-html-xml-conversion-with-original-literals.cpp`
Comment declaration-string regression ensuring enumerator initializers preserve original literal spellings and macro spellings where appropriate (`0x10`, `1u + 010`, `ARG(0x1)`, `MACROCONCAT(3, 2)`, floating literal `0.25e3`). It also highlights one macro case that expands to a concrete value in the declaration text (`weirdMacros = 33`).
