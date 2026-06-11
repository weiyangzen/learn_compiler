# Research: sources/llvm-project/llvm/lib/Target/AArch64/Utils/CMakeLists.txt

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/Utils/CMakeLists.txt`
Purpose: builds the `LLVMAArch64Utils` component from `AArch64BaseInfo.cpp`. Important configuration: links only `Support` and adds the library to component `AArch64`. Integration/study notes: this isolates low-level utility code so both MC-style and backend code can depend on it without pulling in larger codegen libraries.
