# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-templates.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-templates.cpp`
Purpose: broad MS ABI coverage for `auto` NTTPs over integers, chars, signed/unsigned 64-bit extrema, packs, object pointers, and function pointers. Key templates are `AutoParmTemplate`, `AutoParmsTemplate`, and `AutoFunc`; globals/functions `i`, `j`, `Func`, and `Func2` provide pointer targets. Integration role: foundational check for value formatting and pack ordering before/after the newer MSVC compatibility scheme. Risk/study: signedness and large-value formatting are especially easy to get wrong.
