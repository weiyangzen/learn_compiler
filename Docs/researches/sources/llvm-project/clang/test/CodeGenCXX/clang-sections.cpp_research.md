# Research: sources/llvm-project/clang/test/CodeGenCXX/clang-sections.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/clang-sections.cpp`
Broader pragma-section coverage for ELF and Mach-O: globals, statics, functions, local statics, relro, resets to default, and per-target section names. Important symbols are `a`..`p`, `foo`, `goo`, `hoo`, `fptrs`, and `goo`’s local static `lstat_h`; this file is an integration test for frontend pragma state, IR attributes, and backend section selection, with carry-over/reset bugs the main risk.
