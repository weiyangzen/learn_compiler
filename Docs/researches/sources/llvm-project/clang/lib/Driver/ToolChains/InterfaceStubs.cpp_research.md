# Research: sources/llvm-project/clang/lib/Driver/ToolChains/InterfaceStubs.cpp

Source group: `group-004905-ae111566f0a8`
Grouped report: `Docs/researches/groups/group-004905-ae111566f0a8_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/InterfaceStubs.cpp`
- Purpose: implements the driver job that merges interface stub inputs via `llvm-ifs`.
- Important symbols/config:
  - `ifstool::Merger::ConstructJob()` builds `llvm-ifs --input-format=IFS --output-format=...`.
  - Output format switches between ELF and IFS based on `-emit-merged-ifs`.
  - Output filename is rewritten to `.ifso` or `.ifs`, with special-case passthrough for `-o -`.
  - Object inputs are rewritten to adjacent `.ifs` paths before being passed to the merger.
- Dependencies: `Compilation`, `CommonArgs`, LLVM path helpers.
- Integration role: post-processes interface-stub artifacts during stub-emission workflows rather than normal linking.
- Risks:
  - Assumes `.ifs` sidecar files exist beside object files.
  - No validation that remapped inputs actually exist before building the command.
- Study notes: this is a thin command-wrapper today; the comment indicates a future direction toward using an in-process IFS library instead of shelling out.
