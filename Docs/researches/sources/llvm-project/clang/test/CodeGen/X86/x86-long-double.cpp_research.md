# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-long-double.cpp

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-long-double.cpp`
Purpose: Check target/flag-dependent representation and ABI of `long double` on x86/x86_64. Important symbols/config: global `x`, `size = sizeof(x)`, function `foo`; matrix covers default fp80, `-mlong-double-64`, `-mlong-double-128`, and `-malign-double`. Dependencies/integration: checks both storage type/alignment and mangled C++ function signatures (`double`, `x86_fp80`, `fp128`). Risks/study notes: concise ABI reference; alignment and size vary by triple and mode.
