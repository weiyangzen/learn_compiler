# Research: sources/llvm-project/clang/test/CodeGenCXX/function-template-explicit-specialization.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/function-template-explicit-specialization.cpp`
- Purpose: ensures explicit specializations of function templates emit the specialized mangled name rather than a non-template function name.
- Important symbols/config: `template<> void a(int) {}`, `template<> void X::b(int) {}`.
- Dependencies/integration: Itanium ABI mangling test in CodeGenCXX.
- Risks/study notes: linker-facing ABI test; breakage affects explicit specialization symbol identity.
