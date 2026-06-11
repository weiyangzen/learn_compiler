# Research: sources/llvm-project/clang/test/SemaCXX/microsoft-varargs-diagnostics.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/microsoft-varargs-diagnostics.cpp`
- `Purpose / integration`: Diagnostic-quality test for the Windows/MS-style `__va_start` builtin wrapper.
- `Key points`: Cases cover too few args, wrong second/third parameter types, passing non-last arguments, stack locals, and non-pointer addressof substitutes. The emphasis is precise parameter-index/type mismatch diagnostics.
