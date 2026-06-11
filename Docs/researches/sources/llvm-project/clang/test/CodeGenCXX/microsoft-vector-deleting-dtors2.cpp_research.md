# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-vector-deleting-dtors2.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-vector-deleting-dtors2.cpp`
Purpose: regression test that vector deleting destructors are still emitted without unresolved references and trap when no valid vector delete exists. Key symbols are `DrawingBuffer`, `NoExport`, `RefCounted<T>`, and `Test` with deleted sized delete[] overloads. Dependencies/integration: MS ABI plus dllexport/dllimport and sized delete selection; checks both x86 and x64. Risks/study notes: useful for failure-mode study: scalar delete path remains valid while vector-delete-after-array-destroy can intentionally lower to `llvm.trap`.
