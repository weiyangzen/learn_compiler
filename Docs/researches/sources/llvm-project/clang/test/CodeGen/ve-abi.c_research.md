# Research: sources/llvm-project/clang/test/CodeGen/ve-abi.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ve-abi.c`
Purpose: broad VE ABI conformance test for sign/zero extension, complex return/passing, large integer widths, and old-style declarations behaving as variadic. Symbols `fun_*` and `func`/`hoge`; risk is ABI lowering drift for sub-64-bit integers or complex values.
