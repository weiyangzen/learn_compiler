# Research: sources/llvm-project/llvm/lib/DebugInfo/BTF/CMakeLists.txt

Source group: `group-006320-f05a437e33eb`
Grouped report: `Docs/researches/groups/group-006320-f05a437e33eb_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/BTF/CMakeLists.txt`
Builds the `LLVMDebugInfoBTF` component from `BTFParser.cpp` and `BTFContext.cpp`. Important configuration: headers come from `llvm/DebugInfo/BTF`, it depends on `intrinsics_gen`, and only links `Support`. Integration role: declares BTF as a standalone DebugInfo sublibrary. Study notes: the small link set reflects that parsing logic stays mostly in Support/Object-level abstractions.
