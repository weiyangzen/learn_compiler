# Research: sources/llvm-project/clang/tools/clang-shlib/simple_version_script.map.in

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-shlib/simple_version_script.map.in`
Purpose: linker version-script template exporting all symbols under `@LLVM_SHLIB_SYMBOL_VERSION@`. Integration role: used on Linux by `clang-cpp` to control symbol versioning. Risks/study notes: extremely permissive (`global: *;`), so ABI surface is broad.
