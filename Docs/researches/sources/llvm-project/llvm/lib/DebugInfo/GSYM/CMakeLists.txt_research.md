# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/CMakeLists.txt

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/CMakeLists.txt`
- Purpose: defines the `LLVMDebugInfoGSYM` component and its compilation/link surface.
- Important configuration: includes GSYM readers/writers/creators, DWARF transformer, range extraction, line/inline/callsite support, and v1/v2 format support.
- Dependencies: `LLVMMC` build dependency, pthreads in `LINK_LIBS`, and `LINK_COMPONENTS` including `MC`, `Object`, `Support`, `TargetParser`, and `DebugInfoDWARF`.
- Integration role: this library bridges object/DWARF inputs to GSYM output and runtime lookup APIs.
- Risks: explicit dependency on `DebugInfoDWARF` means GSYM conversion paths are tightly coupled to DWARF parsing behavior.
