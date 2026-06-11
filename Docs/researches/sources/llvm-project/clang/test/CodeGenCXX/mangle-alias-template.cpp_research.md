# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-alias-template.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-alias-template.cpp`
- Purpose: ensures alias templates preserve expected mangling distinctions in function calls and template-template-parameter use.
- Important symbols/config: `alloc`, alias `Alloc`, `vector`, alias `Vec`, functions `f/g/h`, and `z()` calling them in several forms.
- Dependencies/integration: Darwin x86_64, C++11.
- Risks/study notes: useful for studying when alias names survive in mangling (`Vec`, `Alloc`) versus when canonical underlying templates dominate.
