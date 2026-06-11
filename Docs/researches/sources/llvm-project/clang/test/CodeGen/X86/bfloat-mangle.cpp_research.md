# Research: sources/llvm-project/clang/test/CodeGen/X86/bfloat-mangle.cpp

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/bfloat-mangle.cpp`
Purpose: validates C++ name mangling for `__bf16` on Itanium and MSVC ABIs.  
Key symbols/config: single `foo(__bf16)` definition; `CHECK` prefixes compare Linux `_Z3fooDF16b` vs MSVC `?foo@@YAXU__bf16@__clang@@@Z`.  
Dependencies/integration: no headers; purely frontend mangling and IR symbol naming.  
Risks/study notes: narrow but important ABI surface; regressions here break linking across translation units rather than code generation.
