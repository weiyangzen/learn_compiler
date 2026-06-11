# Research: sources/llvm-project/clang/test/Modules/Inputs/declare-use/j.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/j.h`
Macro-heavy include test using `ALLOWED_INC` and generated `HDR(a)` include, then `const int j = a * a + b;`. Role is macro-expanded include path tracking. Risk/study: expected-no-diagnostics is the contract.
