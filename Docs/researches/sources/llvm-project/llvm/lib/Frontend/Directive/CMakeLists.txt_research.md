# Research: sources/llvm-project/llvm/lib/Frontend/Directive/CMakeLists.txt

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/Directive/CMakeLists.txt`
- Defines `LLVMFrontendDirective` from `Spelling.cpp`.
- Links only against `Support`, indicating this sublibrary is intentionally lightweight.
- Integration role: packages directive spelling/version lookup utilities independently from heavier frontend components.
