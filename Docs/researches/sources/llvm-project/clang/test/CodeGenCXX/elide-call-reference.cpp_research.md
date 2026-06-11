# Research: sources/llvm-project/clang/test/CodeGenCXX/elide-call-reference.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/elide-call-reference.cpp`

- Purpose: confirms initialization from a function returning `A&` still invokes the copy constructor and destructor for the local object.
- Important symbols/config: `A& a();` and `A x = a();`.
- Dependencies/integration: covers reference-return initialization semantics in CodeGen, not copy elision from prvalues.
- Risks/study notes: easy to misread as copy-elision coverage; the important point is that binding to a returned lvalue reference still materializes a copy into `x`.
