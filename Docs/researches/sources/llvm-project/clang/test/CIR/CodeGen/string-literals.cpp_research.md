# Research: sources/llvm-project/clang/test/CIR/CodeGen/string-literals.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/string-literals.cpp`
Purpose: extends literal coverage to C++ cases: embedded `\0`, arrays of string pointers, wide literals, and `decltype(auto)` returning a literal. Important symbols are `g`, `array`, `zeroPadding`, and `returns_literal`; checks assert private literal globals, pointer arrays built from `#cir.global_view`, and wide-character zero padding. Dependencies: same Android AArch64 target and the CIR/LLVM/OGCG comparison pipeline. Integration role: it verifies that CIR preserves C++ type information for literal expressions, including returning `char const (&)[N]`-like addresses rather than decayed values too early. Risk/study note: `returns_literal` is a useful ABI study point because it checks the exact pointer-to-array return type in CIR, not just the final data contents.
