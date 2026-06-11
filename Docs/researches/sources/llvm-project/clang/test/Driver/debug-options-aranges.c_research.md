# Research: sources/llvm-project/clang/test/Driver/debug-options-aranges.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/debug-options-aranges.c`
Purpose: ensures LTO links forward `-gdwarf-aranges` as linker plugin option `-generate-arange-section`. Role: debug-option propagation to LTO backends. Risk: compile-only debug flags may be dropped at link time.
