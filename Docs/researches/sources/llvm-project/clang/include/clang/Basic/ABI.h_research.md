# Research: sources/llvm-project/clang/include/clang/Basic/ABI.h

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Basic/ABI.h`
- Purpose: declares small enums describing constructor/destructor ABI variants needed by codegen, mangling, and thunk emission.
- Important symbols: `CXXCtorType` (`Complete`, `Base`, `Comdat`, closure variants, `Unified`) and `CXXDtorType` (`Deleting`, `Complete`, `Base`, `Comdat`, `Unified`, `VectorDeleting`).
- Dependencies/integration: standalone ABI vocabulary used across C++ semantic/codegen layers. Risks/study notes: these enum values are part of internal cross-component contracts; adding/reordering variants is low-level and can ripple into mangling and runtime entrypoint selection.
