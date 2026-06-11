# Research: sources/llvm-project/clang/test/CodeGen/exceptions-seh.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/exceptions-seh.c`
Purpose: primary SEH `__try/__except/__finally` lowering suite across x86/x64/ARM/MinGW, including filters, nested try blocks, `_exception_code`, captured locals, and return-value paths. Symbols `safe_div`, `filter_expr_capture`, `nested_try`, `basic_finally`, `except_return`, `exception_code_in_except`, etc. are central; risks are personality/filter ABI differences and proper local recovery in helper/filter functions.
