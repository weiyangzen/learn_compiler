# Research: sources/llvm-project/clang/test/CodeGen/long_double_fp128.cpp

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/long_double_fp128.cpp`
Purpose: verifies that C++ mangling and LLVM IR parameter types for `long double` and `_Complex long double` vary correctly by target. The single function `test(long, float, double, long double, long double _Complex)` is checked across Android GNU/x86 and PowerPC triples for `fp128`, `x86_fp80`, `ppc_fp128`, and even plain `double` on 32-bit Android. Integration role: this ties Clang AST type lowering to Itanium mangling, so it protects binary compatibility. Risk: very target-specific expectations mean any ABI policy change will intentionally break this file.
