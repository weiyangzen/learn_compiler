# Research: sources/llvm-project/clang/test/CodeGenCXX/extern-c.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/extern-c.cpp`

- Purpose: checks namespace-scope `extern "C"` / `extern "C++"` naming, emission, internal aliases for used statics, and a member function defined under `extern "C"` syntax.
- Important symbols/config: globals in namespace `foo`, anonymous-namespace objects exported through `extern "C"`, used static variables/functions inside an `extern "C"` block, and `PR19411::A::f`.
- Dependencies/integration: covers linkage naming, alias generation for internal entities exposed under C linkage spelling, and preservation of C++ mangling where required.
- Risks/study notes: the test demonstrates that `extern "C"` affects linkage names, not object identity or storage duration. The “used static in extern C block” aliasing behavior is easy to overlook.
