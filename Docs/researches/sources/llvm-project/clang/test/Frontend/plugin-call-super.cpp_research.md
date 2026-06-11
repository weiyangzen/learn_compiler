# Research: sources/llvm-project/clang/test/Frontend/plugin-call-super.cpp

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/plugin-call-super.cpp`
Purpose: tests a plugin-enforced `[[clang::call_super]]` contract. It covers valid multi-base overrides, warning on a final method marked `call_super`, and warning when an override omits a required base call.
