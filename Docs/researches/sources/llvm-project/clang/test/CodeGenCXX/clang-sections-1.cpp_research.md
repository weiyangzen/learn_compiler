# Research: sources/llvm-project/clang/test/CodeGenCXX/clang-sections-1.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/clang-sections-1.cpp`
ELF-only test for `#pragma clang section` on `bss`, `data`, and `rodata`, verifying both IR function attributes (`"bss-section"`, `"data-section"`, `"rodata-section"`) and final assembly section directives. Key globals are `a`..`e`; study the distinction between constant init (`a`) and dynamic init (`b`), because section propagation must survive that split.
