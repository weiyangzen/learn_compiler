# Research: sources/llvm-project/clang/test/CodeGenCXX/msabi-blocks.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/msabi-blocks.cpp`
Purpose: ensures MS ABI mangling for static locals inside blocks/lambdas remains unique across scopes, templates, inlines, member initializers, and default args. Important symbols are the many synthesized `?i@?...` globals stemming from block invokes in `b`, `f`, `g<T>`, `h`, `s`, and `t::u`. Dependencies/integration: blocks support plus MS name mangling on x86/x64 Windows. Risks/study notes: purely naming/linkage focused; great reference for how deeply nested block contexts are encoded.
