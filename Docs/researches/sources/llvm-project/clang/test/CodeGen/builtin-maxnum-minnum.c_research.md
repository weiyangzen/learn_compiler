# Research: sources/llvm-project/clang/test/CodeGen/builtin-maxnum-minnum.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-maxnum-minnum.c`
CodeGen/FileCheck regression for `__builtin_elementwise_minnum`/`maxnum` on `_Float16`, `__bf16`, `float`, `double`, and `long double` vector typedefs under `-std=c++20`, `x86_64`, `-disable-llvm-passes -O3`. It verifies direct lowering to `llvm.minnum/maxnum` vector intrinsics plus the special byval ABI for `<2 x x86_fp80>`; the notable risk/study point is that `pfmax80` intentionally calls `__builtin_elementwise_minnum`, so this file also guards against long-double vector semantic mismatches or copy/paste regressions.
