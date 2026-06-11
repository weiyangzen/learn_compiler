# Research: sources/llvm-project/clang/tools/clang-nvlink-wrapper/CMakeLists.txt

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-nvlink-wrapper/CMakeLists.txt`
Purpose: build recipe for `clang-nvlink-wrapper`. Important configuration: enables LLVM components for bitcode/LTO/object/option/support/codegen work, table-generates `NVLinkOpts.inc`, and links only `clangBasic` on the Clang side. Integration role: this tool is intentionally standalone around NVIDIA linking deficiencies, so build deps are mostly LLVM backend/link-time pieces. Risks/study notes: dependence on generated option parser means option changes must stay synchronized with `NVLinkOpts.td`.
