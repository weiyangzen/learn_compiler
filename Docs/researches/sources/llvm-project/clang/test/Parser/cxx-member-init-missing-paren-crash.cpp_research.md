# Research: sources/llvm-project/clang/test/Parser/cxx-member-init-missing-paren-crash.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-member-init-missing-paren-crash.cpp`
- Purpose: crash regression for missing `)` in constructor initializer `ab_(false {}`.
- Key items: class `Test`, ctor, getter, missing final semicolon/brace context.
- Role / risks / notes: ensures recovery through broken member-initializer lists without hard failure.
