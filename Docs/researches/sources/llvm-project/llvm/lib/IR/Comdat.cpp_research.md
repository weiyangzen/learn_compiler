# Research: sources/llvm-project/llvm/lib/IR/Comdat.cpp

Source group: `group-006345-5b3b0ebe0370`
Grouped report: `Docs/researches/groups/group-006345-5b3b0ebe0370_research.md`

## `sources/llvm-project/llvm/lib/IR/Comdat.cpp`
- Purpose: implements `Comdat` basics plus C API wrappers in `llvm-c/Comdat.h`.
- Important symbols: `Comdat` move/default constructors, `getName()`, `addUser()`, `removeUser()`, `LLVMGetOrInsertComdat()`, `LLVMGetComdat()`, `LLVMSetComdat()`, `LLVMGetComdatSelectionKind()`, `LLVMSetComdatSelectionKind()`.
- Dependencies: touches `Module`, `GlobalObject`, `Value`, `StringMapEntry`, and C API `wrap`/`unwrap` bridging.
- Integration role: connects IR-level COMDAT groups to globals and exposes selection-kind control to embedders using the C API.
- Risks: C API assumes the `LLVMValueRef` given to `LLVMGetComdat`/`LLVMSetComdat` unwraps to `GlobalObject`; wrong-type callers will fail via LLVM casting rules. Selection-kind conversion must stay in sync with both C and C++ enums.
- Study notes: behavior here is mostly glue; real COMDAT semantics live in object emission/linker interaction, not in this file.
