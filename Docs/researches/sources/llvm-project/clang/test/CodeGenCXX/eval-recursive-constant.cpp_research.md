# Research: sources/llvm-project/clang/test/CodeGenCXX/eval-recursive-constant.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/eval-recursive-constant.cpp`

- Purpose: ensures mutually recursive constant definitions do not crash constant evaluation/IR emission.
- Important symbols/config: `extern const int a,b; const int a=b,b=a; int c()`.
- Dependencies/integration: covers front-end constant initialization handling for recursive references.
- Risks/study notes: there are no checks; the main value is that Clang tolerates the recursive constant setup.
