# Research: sources/llvm-project/clang/lib/Support/CMakeLists.txt

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Support/CMakeLists.txt`
Purpose: builds `clangSupport` and a special `clangSupport_tablegen` alias/static variant usable by tablegen tools without conflicting LLVM dylib linkage. Important configuration: temporarily removes `clang-tablegen-targets` from `LLVM_COMMON_DEPENDS`, defines `clangSupport_sources` as `RISCVVIntrinsicUtils.cpp`, and conditionally creates an alias or static `add_llvm_library` target. Integration role: isolates clang-side support utilities for normal libraries and tablegen executables. Study notes/risk: the conditional `LLVM_LINK_LLVM_DYLIB` branch exists specifically to avoid linking `LLVMSupport` twice.
