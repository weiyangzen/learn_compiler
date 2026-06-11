# Research: sources/llvm-project/clang/test/CodeGenCXX/duplicate-mangled-name.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/duplicate-mangled-name.cpp`

- Purpose: checks diagnostics for multiple entities defining the same mangled name, while allowing mere declarations with colliding names.
- Important symbols/config: `TEST1` and `TEST3/TEST4` intentionally create clashes between C++ members/globals and `extern "C"` declarations spelled as their mangled names; `TEST2` proves declarations alone are okay.
- Dependencies/integration: exercises Clang’s ODR-ish front-end validation against mangled symbol names before IR emission.
- Risks/study notes: this is symbol-table collision logic, not semantic overloading. Useful distinction: declaration collisions are tolerated; definition collisions are rejected.
