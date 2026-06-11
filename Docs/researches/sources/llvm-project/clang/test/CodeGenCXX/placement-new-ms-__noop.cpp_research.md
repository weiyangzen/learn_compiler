# Research: sources/llvm-project/clang/test/CodeGenCXX/placement-new-ms-__noop.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/placement-new-ms-__noop.cpp`
Purpose: regression for MS `__noop` extension inside placement-new argument syntax. Important symbols: `S::operator new(size_t,int)` and `main` with `new (__noop) S` variants. Dependencies/integration: x86_64 Windows MSVC, MS extensions, C++11. Risks/study notes: ensures `__noop` collapses to `0` cleanly in this syntactic position and still resolves the correct placement allocator.
