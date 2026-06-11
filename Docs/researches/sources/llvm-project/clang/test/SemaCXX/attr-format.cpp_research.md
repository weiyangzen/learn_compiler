# Research: sources/llvm-project/clang/test/SemaCXX/attr-format.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-format.cpp`
Purpose: broad C++23 format-attribute suite for free/static/member/explicit-object functions, `format_arg`, operator call, variadic templates, and many argument-type mismatches. Important symbols are `printf`, `S`, `foo::format`, and the `do_format()` cases including `__fp16` and function pointers. Integration role is format-index calculation in C++ method contexts and ordinary format checking.
