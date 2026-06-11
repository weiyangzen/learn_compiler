# Research: sources/llvm-project/llvm/lib/TableGen/CMakeLists.txt

Source group: `group-006395-d9a58b18f17a`
Grouped report: `Docs/researches/groups/group-006395-d9a58b18f17a_research.md`

## `sources/llvm-project/llvm/lib/TableGen/CMakeLists.txt`
- Purpose: declares the `LLVMTableGen` component library and enumerates its source set.
- Important configuration: `add_llvm_component_library(LLVMTableGen ...)` lists the compilation units, exposes headers from `${LLVM_MAIN_INCLUDE_DIR}/llvm/TableGen`, and links only against the `Support` LLVM component.
- Integration role: build-system manifest for the core TableGen library; adding/removing backend/parser files here changes what ships in the component.
- Study notes: this file establishes that the backend implementations in this manifest are part of a single library, not standalone tools.
