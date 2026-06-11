# Research: sources/llvm-project/clang/test/CIR/CodeGen/string-literals.c

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/string-literals.c`
Purpose: tests CIR emission of C string literals as globals, including exact-size arrays, oversized arrays, empty strings, and embedded nul spelling. Important symbols are globals `g_str`, `g_oversized`, `g_exact` and functions `f1`/`f2`/`f3`; the notable CIR form is `#cir.const_array<..., trailing_zeros>`. Dependencies are minimal: `aarch64-none-linux-android21`, `-fclangir`, and FileCheck against CIR, lowered LLVM, and OGCG. Integration role: it checks that CIR interns string constants into private globals and returns their addresses with the right array extents. Risk/study note: the CIR vs OGCG distinction around `private`/`unnamed_addr` means this file is mostly about storage representation, not frontend semantic edge cases.
