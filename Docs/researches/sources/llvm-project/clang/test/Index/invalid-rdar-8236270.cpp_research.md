# Research: sources/llvm-project/clang/test/Index/invalid-rdar-8236270.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/invalid-rdar-8236270.cpp`
Malformed-TU crash regression. Despite ending with incomplete `int main(`, the file should still expose partial declarations for `struct abc *P` and `main` itself. Integration is frontend recovery stability, not semantic correctness.
