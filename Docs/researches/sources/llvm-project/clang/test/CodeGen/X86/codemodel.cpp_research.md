# Research: sources/llvm-project/clang/test/CodeGen/X86/codemodel.cpp

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/codemodel.cpp`
Purpose: tests per-global `__attribute__((model("...")))` emission into LLVM IR code model metadata.  
Key symbols/config: static/global variables `v1`, `v2`, templated `v3<int>`, and function-pointer global `v4`; `CHECK` asserts `code_model "small"` or `"large"` on each.  
Dependencies/integration: no headers; pure frontend IR generation test.  
Risks/study notes: template instantiation is included deliberately, so this is not only about ordinary globals but also attribute preservation through C++ instantiation paths.
