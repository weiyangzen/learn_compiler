# Research: sources/llvm-project/clang/test/CodeGenCXX/msvc-vector-deleting-dtors-sized-delete.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/msvc-vector-deleting-dtors-sized-delete.cpp`
Purpose: checks vector deleting destructors compute and pass full array size to class/global sized `operator delete[]`. Key symbols are `Test`, its class-specific `operator delete[](void*, size_t)`, and `test()`. Dependencies/integration: x86/x64 MSVC vector deleting dtor ABI plus sized delete selection. Risks/study notes: the important detail is total-bytes calculation including cookie, not just element count.
