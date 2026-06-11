# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-vector-deleting-dtors-new-array.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-vector-deleting-dtors-new-array.cpp`
Purpose: checks that array allocation triggers emission of vector deleting destructors even when the normal destructor is declared elsewhere or defaulted out-of-line. Key symbols are classes like `ForwardDeclared`, `DefinedInTU`, `DeclDerived`, `InlineDefaulted`, `OutOfLineDefaulted`, `Container<int>`, and `TemplateAllocated`, with `CHECK-NOT` cases for non-allocated/non-virtual cases. Dependencies/integration: x64 MSVC ABI, `new[]` codegen, dllexport/dllimport, explicit template instantiation. Risks/study notes: important distinction is “needs vector deleting dtor because array new appears in TU” vs ordinary virtual destructor presence.
