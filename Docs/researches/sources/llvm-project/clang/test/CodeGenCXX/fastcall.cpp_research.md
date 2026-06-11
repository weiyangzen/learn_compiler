# Research: sources/llvm-project/clang/test/CodeGenCXX/fastcall.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/fastcall.cpp`

- Purpose: checks x86 `fastcall` lowering for references and class-by-value parameters.
- Important symbols/config: `foo1(int&)`, `foo2(S1,int)`, and callers `bar1`, `bar2`.
- Dependencies/integration: covers `x86_fastcallcc` plus `inreg` placement for reference/object/int parameters on 32-bit x86.
- Risks/study notes: small ABI regression test; useful when tracing how non-trivial by-value objects are still passed as pointers under calling convention rules.
