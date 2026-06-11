# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-attach-clause.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-attach-clause.cpp`
Purpose: C++ attach-clause validation including templates and user-defined pointer conversion on `S`. The test still rejects `attach(s)` despite `operator int*()`, showing the clause wants a variable/subobject of pointer type rather than an arbitrary convertible expression. Template `Templ` expands the same rules over dependent variables and a non-reference NTTP `R1`. Integration role: ensures attach semantics use declared type/operand-form rules, not general C++ convertibility. Risk/study note: this distinction is easy to regress if clause checking starts from implicit conversions too early.
