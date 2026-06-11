# Research: sources/llvm-project/clang/tools/clang-shlib/CMakeLists.txt

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-shlib/CMakeLists.txt`
Purpose: build recipe for shared `clang-cpp` library by aggregating object files from all static Clang libs. Important configuration: aborts when `LLVM_ENABLE_PIC` is off, collects object libraries or `-force_load` inputs, filters redundant `clang*` deps, emits Linux version-script and `-Bsymbolic-functions`, and exports all symbols on MinGW/Cygwin. Integration role: packages Clang as one shared ABI surface while avoiding duplicate LLVM/Clang global data issues. Risks/study notes: object aggregation vs dependency filtering is platform/build-mode sensitive; symbol-export policy differs across Xcode, Linux, MinGW, and toolchain-install modes.
